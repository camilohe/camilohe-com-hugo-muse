---
title: "Working behind a corporate proxy: apt and curl in WSL, VS Code extensions and build agents"
date: 2026-12-30
description: "Where to set the proxy for apt and curl in WSL, for VS Code extensions, and for self-hosted Azure Pipelines agents, plus how to fix certificate errors without turning off TLS checks."
tags: ["proxy", "wsl", "linux", "vscode", "azure-devops"]
draft: false
---

Behind a corporate proxy, each tool finds the proxy in its own place. Setting `http_proxy` in your shell fixes curl, but apt run with `sudo` can still fail, and a self-hosted build agent needs its own proxy settings. These are the settings I keep in my notes for apt and curl in WSL, VS Code extensions, and self-hosted Azure Pipelines agents, checked against the current docs. In the examples, `proxy.example:8080` stands for your proxy.

## curl and other command-line tools in WSL

For curl and many other command-line tools, set the proxy in environment variables. [curl's documentation](https://everything.curl.dev/usingcurl/proxies/env.html) describes how it reads them. My 2020 notes put them in `~/.bashrc`:

```bash
export http_proxy=http://proxy.example:8080
export https_proxy=http://proxy.example:8080
export no_proxy=localhost,127.0.0.1,.corp.example
```

Set both `http_proxy` and `https_proxy`. The name says which kind of URL you are requesting, not which protocol the proxy speaks, so `https_proxy` usually starts with `http://` too. curl only reads `http_proxy` in lowercase, because a CGI script can receive an `HTTP_PROXY` variable from a request header. The other names, such as `HTTPS_PROXY`, work in either case.

Testing on Linux with curl 8.14.1 and a local proxy confirmed this. With only `http_proxy` set, a request to an `https://` URL went out directly. With `https_proxy` or `HTTPS_PROXY` set, it went through the proxy. `no_proxy=example.com` and `NO_PROXY=.example.com` both skipped the proxy. A `proxy = "http://proxy.example:8080"` line in `~/.curlrc` also worked.

If the proxy needs NTLM authentication, my 2018 notes use curl on Windows like this:

```powershell
$env:HTTPS_PROXY = 'http://proxy.example:8080'
curl.exe -v --proxy-ntlm -U : https://example.com/file.txt
```

`--proxy-ntlm` selects NTLM for the proxy, and `-U :` sends an empty user name and password. My notes added `-k`, which turns off certificate checks. I left it out here, because trusting the corporate CA fixes the same error without weakening TLS.

Note that environment variables set in your shell don't reach programs started another way, such as a service or a build agent running under its own account.

On Windows 11 22H2 and later, WSL can copy the Windows proxy settings into the Linux environment. Add this to `.wslconfig` in your Windows user profile:

```ini
[wsl2]
autoProxy=true
```

## apt

apt reads `http_proxy`, but `sudo` resets the environment by default, so `sudo apt update` can miss the proxy you set in `~/.bashrc`. A file under `/etc/apt/apt.conf.d/` applies to every apt run. My notes use `/etc/apt/apt.conf.d/proxy.conf`:

```text
Acquire::http::proxy "http://proxy.example:8080";
Acquire::https::proxy "http://proxy.example:8080";
```

The notes also show the same settings as a block:

```text
Acquire {
  HTTP::proxy "http://proxy.example:8080";
  HTTPS::proxy "http://proxy.example:8080";
}
```

Testing apt 3.0.4 on Debian with both versions of the file in `/etc/apt/apt.conf.d/` sent `apt-get update` through the local proxy for both an `http://` and an `https://` repository, and traffic went out directly again once the file was removed. You can check which proxy apt will use with `apt-config dump | grep -i proxy`.

To reach an internal mirror directly, apt accepts the special value `DIRECT`, either for all hosts or for one host with `Acquire::http::Proxy::packages.example.com "DIRECT";`.

## VS Code extensions

My 2016 notes set the proxy in the VS Code user settings, and a 2018 note uses the same settings when the C# extension failed to download its dependencies (OmniSharp and the debugger) behind a proxy:

```json
{
  "http.proxy": "http://proxy.example:8080",
  "http.proxyStrictSSL": true
}
```

My notes set `"http.proxyStrictSSL": false`, with a comment that it may not be needed. I'd keep it `true` and add the corporate CA instead, as described under certificate errors below.

VS Code has changed since those notes. Its current [network documentation](https://code.visualstudio.com/docs/setup/network) says that VS Code uses the Chromium network stack, which reads the system proxy settings, so the proxy should be picked up automatically. The same page says `http.proxy`, `http.proxyStrictSSL` and `http.proxyAuthorization` are now legacy settings, respected only by extensions and by the command line (`code --install-extension ...`). Those are exactly the parts that failed in my notes, so the settings are still worth trying for extension downloads. The proxy URL must start with `http://` or `https://`.

The VS Code docs list the hosts that extensions download from. For C# and C++ dependencies, that includes `download.visualstudio.microsoft.com`, and the Marketplace uses `marketplace.visualstudio.com` and `*.gallerycdn.vsassets.io`. If a download still fails with the proxy set, check whether the proxy or firewall allows those hosts.

## Self-hosted Azure Pipelines agents

A self-hosted agent gets its proxy when you configure it, as described in [Run a self-hosted agent behind a web proxy](https://learn.microsoft.com/en-us/azure/devops/pipelines/agents/proxy?view=azure-devops). My 2020 notes configure deployment agents with `--proxyurl`, `--proxyusername` and `--proxypassword`:

```powershell
.\config.cmd --url https://dev.azure.com/example-org/ --auth pat --pool default --proxyurl "http://proxy.example:8080" --proxyusername "proxy-user" --proxypassword "<password>"
```

On Linux and macOS the script is `config.sh` with the same options. The agent saves the proxy URL in a `.proxy` file in its root folder, and Microsoft's docs say the credentials go to the Windows Credential Store, the macOS Keychain, or an encrypted file on Linux.

A few details from the agent docs matter in practice:

- The agent passes its proxy settings to tasks as environment variables, but many tools ignore them. `curl` and `dotnet`, for example, may still need `http_proxy` set on the machine.
- To skip the proxy for some URLs, create a `.proxybypass` file in the agent root folder with one regular expression per line.
- If the proxy uses NTLM and the agent gets `407` errors, `--usebasicauthforproxy` makes it use Basic authentication, if the proxy allows that.

## Certificate errors

A proxy that inspects TLS traffic re-signs HTTPS responses with a corporate CA. If the tool doesn't trust that CA, you get errors such as curl's `SSL certificate problem: unable to get local issuer certificate`. The fix is to trust the corporate CA, not to turn off verification with `-k` or `"http.proxyStrictSSL": false`.

On Ubuntu or Debian, including WSL, copy the CA certificate (PEM format) into the system store:

```bash
sudo cp corp-root-ca.crt /usr/local/share/ca-certificates/
sudo update-ca-certificates
```

Some tools carry their own CA list and don't read the system store:

- curl uses the system bundle by default on most Linux builds, and `--cacert corp-root-ca.crt` or the `CURL_CA_BUNDLE` environment variable points it at another bundle.
- [Node.js](https://nodejs.org/api/cli.html#node_extra_ca_certsfile) adds the certificates in the file named by `NODE_EXTRA_CA_CERTS`. Recent versions can also read the system store with `NODE_USE_SYSTEM_CA=1`.
- VS Code on Linux uses the system trust store and the NSS store. The VS Code docs add the CA to NSS with `certutil -A -n "ProxyCA" -t "CT,," -i corp-root-ca.crt -d sql:$HOME/.pki/nssdb`.

Testing on Linux with a throwaway root CA, an intermediate CA, and a local HTTPS server showed the same errors. curl failed with `unable to get local issuer certificate` until the root was passed with `--cacert`, including when the request went through the local proxy. Node.js failed with `UNABLE_TO_GET_ISSUER_CERT_LOCALLY` and worked with `NODE_EXTRA_CA_CERTS` pointing at the root. When the server sent only its own certificate without the intermediate, curl still failed with the root trusted, and OpenSSL reported `unable to verify the first certificate`. Node.js reported `UNABLE_TO_VERIFY_LEAF_SIGNATURE`. In that case the missing intermediate is the problem, and adding the root alone won't help. `openssl s_client -connect host:443 -showcerts` shows which certificates the server sends.

If a self-hosted agent fails with a certificate error, [Microsoft's docs for agents connecting to a server with a private certificate](https://learn.microsoft.com/en-us/previous-versions/azure/devops/pipelines/agents/certificate?view=azure-devops-2020) say to install that certificate in the OS certificate store. They advise against `--sslskipcertvalidation`.
