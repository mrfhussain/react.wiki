## Connecting React App to Local MongoDB
1. in `src\context\SocketContext.tsx`
2. in the line with `const socket = io(env.REACT_APP_WEBSOCKET_URL, {`
3. change `REACT_APP_WEBSOCKET_URL` to `LOCAL_WEBSOCKET_URL` for local MongoDB connection
4. in the `.env` file set the following `LOCAL_WEBSOCKET_URL='ws://localhost:5000'`

## Connecting React App to Cloud MongoDB
Instead of the above keep `REACT_APP_WEBSOCKET_URL='wss://<the-url-to-hosted-backend>:<port-number>'`