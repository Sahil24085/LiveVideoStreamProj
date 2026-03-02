<h3>Website is live and hosted at <a href="https://livevideostreamproj.onrender.com/">livestream-app</a></h3>
<div align="center"><img src="/client/public/streamly-ytx-template.png" /></div>

<div align="center">
<h1>livestream-app 🎥🔴🔊</h1>
livestream-app 🎥🔴🔊 - A <strong>real-time</strong> video steaming and <strong>live calling</strong> web application designed to enable <strong>seamless communication</strong> through <strong>high-quality video and audio</strong>. Perfect for both one and one interactions in real-time.
</div>
<br/>
<br/>
 
<!-- <div align="center">
 <video src="https://github.com/user-attachments/assets/0ad2685e-e997-4567-a92b-7ec3022ddb2a"  autoplay muted loop /> 
</div> -->
<br/>
  
<h2>Zero Compromise on Privacy</h2>

✅ 100% Free and Open Source\
✅ 100% Encrypted\
✅ 100% Private\
✅ 0% Personal Data stored

<br>

<h1>Key Features of LiveStreamApp:</h1>

<br>

> [!CAUTION]
>
> <h3>Unique Room Access 🔒</h3>
>
> > Users must enter a username and unique room number before sharing it with others. This ensures a secure and exclusive real-time communication session.

<br>

> [!NOTE]
>
> <h4>Seamless Camera Switching On Mobile🤳🏻</h4>
> <ul>
> <li> During a live call, users can switch their camera without any interruptions based on their devices, allowing for a flexible and smooth experience.
> </li></ul>
> <h4>Call Control Options 🔇 </h4>
> <ul>
> <li>Users have the ability to mute themselves or disconnect from the call at any time, giving them full control over their communication.</li>
> </ul>
> <h4>Reconnection Support 🚪</h4>
> <ul>
> <li>If a user disconnects, they can easily rejoin the room. Simply send a request to rejoin, and once approved by the connected peer, the communication can resume without any disruption.</li>
> </ul>

> [!IMPORTANT]
>
> Each user has the <kbd>reload stream</kbd> option available in their chat room, which enables both users to connect for real-time communication. In case the stream doesn't load, use the above option.
>
> The repo contains two directories, <kbd>client</kbd> and <kbd>server</kbd>, and you can use the project by installing the npm packages in both of the respective directories.


<details>
  <summary>You know what's absolutely free?</summary>


</details>


<h3>Install my project with npm<h3>

```bash
  Run the following command only if you are outside both the client and server directories.

  npm install --prefix ./server && npm i --prefix ./client

  npm run --prefix ./server dev && npm run --prefix ./client dev

  Or simply follow the given command only if you are inside either the client or server directory.

  npm install
  npm run dev (for development server)
  npm run dev
  # or
  yarn add
  yarn dev
  # or
  pnpm dev
  npm run build (for Production)
  npm run preview (To View Production Server )

```

<div align="center">
Open <a href='http://localhost:5173'>http://localhost:5173</a> in your browser to see the result.
<br>
<br>
Pleasure contributing 🕶️ <br>
Sahil Kumar

## Deploying to Render

Quick steps to deploy this repo to Render (two services: server and client):

- Create a new Render account and connect your GitHub repo.
- Add the `render.yaml` file at the repo root (already present) so Render can auto-detect services.

Server (web service):

- build command: `npm install`
- start command: `npm start`
- service root/path: `server`

Static client (static site):

- build command: `npm install && npm run build`
- publish path: `dist` (Render will serve `client/dist`)
- service root/path: `client`

Environment: Render provides a `PORT` environment variable — the server uses `process.env.PORT` if set.

After creating the two services in Render and linking your repo, deploy the `main` branch and Render will build and publish both the client and server.

</div>
