# GitHub Pages deployment

Pushing to `master` builds the Blazor WebAssembly client and deploys it to
<https://jamesbinksgbssg.github.io/Chat_Test/>. GitHub Pages serves only the
static client; it cannot host the .NET server or SignalR chat hub.

To enable chat:

1. Deploy `BlazorSignalRApp/BlazorSignalRApp` to a host that supports ASP.NET
   Core, so the `/chathub` SignalR endpoint is available over HTTPS.
2. In the repository's **Settings → Secrets and variables → Actions → Variables**,
   add `CHAT_HUB_URL` with the full public hub URL, for example
   `https://your-backend.example.com/chathub`. This is a public URL, not a secret.
3. Ensure the backend allows browser requests from
   `https://jamesbinksgbssg.github.io`. The server project includes this origin
   in its CORS policy by default; update it if you use a custom Pages domain.

The workflow can also be started manually from the repository's **Actions** tab.
