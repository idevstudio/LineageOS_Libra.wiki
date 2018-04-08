1. Install `socat`.  For example, on Debian/Ubuntu, just `sudo apt-get install socat`.
2. Create a script called `gitproxy` in your bin directory;

`#!/bin/sh`

`# Use socat to proxy git through an HTTP CONNECT firewall.`

`# Useful if you are trying to clone git:// from inside a company.`

`# Requires that the proxy allows CONNECT to port 9418.`

`# Save this file as gitproxy somewhere in your path (e.g., ~/bin) and then run`

`#   chmod +x gitproxy`

`#   git config --global core.gitproxy gitproxy`

`# Configuration. Common proxy ports are 3128, 8123, 8000.`

`_proxy=proxy.yourcompany.com`

`_proxyport=3128`


`exec socat STDIO PROXY:$_proxy::,proxyport=$_proxyport`

3. Configure `git` to use it:
`$ git config --global core.gitproxy gitproxy`

End:
That’s it!  Your git clone commands should now transparently accept git:// URLs.