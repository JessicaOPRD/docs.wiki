## Dirty Input

### Requests to Other Services

| If... | Be wary of... | Exploits...
| - | - | -
| Application accepts a **remote IP address or URL as a user-provided parameter** and you intend to retrieve its contents | [Server-side request forgery](https://learn.snyk.io/lessons/ssrf-server-side-request-forgery/javascript/) – [OWASP Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html) | ⚪ Pivoting ⚪ Server's access to internal endpoints including localhost ports, well-known/guessable IPs of other services, etc. ⚪ Essentially you've accidentally created an open reverse proxy to anything your server can see/access 🔴 Potent if contents are rendered to external browser

## Session Abuse

| If... | Be wary of... | Exploits... | Mitigation
| - | - | - | -
| Application checks user session before performing an action on their behalf | [Cross-site request forgery](https://en.wikipedia.org/wiki/Cross-site_request_forgery) – "session riding" | ⚪ User being logged into your application when they visit a malicious source ⚪ Server's trust in browser cookies regardless of request origin ⚪ Can happen via image GET, hidden form POST, JavaScript asynchronous request, etc. 🔴 Potent if victim has elevated privileges | ⚪ Traditional GET requests should not perform action ⚪ Traditional POST requests should be paired with CSRF tokens ⚪ Asynchronous JavaScript managed via [Same-origin policy (SOP)](https://en.wikipedia.org/wiki/Same-origin_policy) and [Cross-origin resource-sharing (CORS)](https://en.wikipedia.org/wiki/Cross-origin_resource_sharing) — must avoid `Access-Control-Allow-Origin: *` — I have also seen many call for using CSRF tokens with JavaScript but it can be tricky depending on overall architecture/framework ⚪ Newer server-side `SameSite` cookie attribute prevents cookies from being attached when the request originates from somewhere else — however the browser is responsible for actual implementation/prevention