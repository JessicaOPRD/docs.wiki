## Dirty Input

### Requests to Other Services

| If... | Be wary of... | Exploits...
| - | - | -
| Application accepts a **remote IP address or URL as a user-provided parameter** and you intend to retrieve its contents | [Server-side request forgery](https://learn.snyk.io/lessons/ssrf-server-side-request-forgery/javascript/) – [OWASP Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html) | ⚪ Pivoting ⚪ Server's access to internal endpoints including localhost ports, well-known/guessable IPs of other services, etc. ⚪ Essentially you've accidentally created an open reverse proxy to anything your server can see/access ⚪ Potent if contents are rendered to external browser