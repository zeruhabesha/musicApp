# Music Album App

A music album app with a React client and an Express API. You can add songs, browse them and play them.

## Features

- Add, edit and delete songs
- Image and audio uploads
- Song statistics

## Built with

React, Material UI, Bootstrap, Express, MongoDB (Mongoose)

## Getting started

You need Node.js and a local MongoDB server. The API connects to the address in `server/index.js`.

Start the API (port 4000):

```bash
git clone https://github.com/zeruhabesha/musicApp.git
cd musicApp/server
npm install
node index.js
```

Then start the client in a second terminal:

```bash
cd musicApp/client
npm install --legacy-peer-deps
npm start
```

## Related

- [music-project](https://github.com/zeruhabesha/music-project): the first version
