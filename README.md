# ♟️ Chess - Multiplayer Online Chess with OAuth Kick

A real-time multiplayer chess game with OAuth2 authentication from Kick, spectator support, and live game tracking.

## 🎯 Features

- ✅ **OAuth2 Kick Authentication** - Complete OAuth2 + PKCE integration
- ✅ **Multiplayer Lobbies** - Create and join game rooms
- ✅ **Real-Time Communication** - Socket.IO for instant updates
- ✅ **Live Chess Moves** - Real-time move validation and updates
- ✅ **Spectator Mode** - Watch games live without participating
- ✅ **Spectator Hidden Moves** - Spectators see "?" until moves are revealed
- ✅ **Live Score Tracking** - Real-time score updates
- ✅ **Room Management** - Create, join, and leave rooms dynamically

## 📋 Prerequisites

- Node.js (v14 or higher)
- npm
- A registered application on Kick OAuth

## 🔐 Kick OAuth Setup

### Register on Kick
1. Access [Kick Developer Console](https://id.kick.com/)
2. Register a new OAuth2 application
3. Get your `CLIENT_ID` and `CLIENT_SECRET`
4. Configure the redirect URI:
   - Production: `https://YOUR_BACKEND/auth/kick/callback`
   - Local: `http://localhost:3000/auth/kick/callback`

### Environment Variables

Create a `.env` file or set the following environment variables:

```bash
# OAuth Credentials
KICK_CLIENT_ID="your_client_id"
KICK_CLIENT_SECRET="your_client_secret"
# Must match what you registered on Kick (backend)
KICK_REDIRECT_URI="https://YOUR_BACKEND/auth/kick/callback"

# Frontend (Vercel) to redirect user after login
APP_ORIGIN="https://YOUR_FRONTEND.vercel.app"

# Scopes (optional - default)
KICK_SCOPE="user:read channel:read channel:write chat:write streamkey:read events:subscribe moderation:ban kicks:read"

# OAuth Endpoints (optional - default)
KICK_AUTH_URL="https://id.kick.com/oauth/authorize"
KICK_TOKEN_URL="https://id.kick.com/oauth/token"
KICK_USERINFO_URL="https://api.kick.com/public/v1/users"
```

**Note**: The server uses PKCE (Proof Key for Code Exchange) for maximum security.

## 🚀 Installation and Execution

1. Navigate to the project directory:
```bash
cd "ajedrez"
```

2. Install dependencies:
```bash
npm install
```

3. Start the server:
```bash
npm start
```
or
```bash
node server.js
```

4. Open your browser at:
```
http://localhost:3000
```

## 🚀 Online Deployment (Vercel + Backend)

To run on a public URL, use Vercel for the frontend and a Node host for the backend (Socket.IO).
Read `DEPLOYMENT.md` and configure `config.js` + environment variables.

## 🎮 How to Play

### For Players:
1. **Login** - Click "Login with Kick" or enter a username
2. **Join Lobby** - View available rooms or create a new one
3. **Play Chess** - Make your moves using standard chess rules
4. **Checkmate** - Capture the enemy king to win!
5. **Win** - Be the first to checkmate your opponent

### For Spectators:
1. **Login** - Same as players
2. **Join as Spectator** - Access a room in spectator mode
3. **Watch** - Moves appear as "?" until revealed
4. **Follow the Game** - Watch the game state in real-time

## 📏 Chess Rules

- **Pawn**: Moves forward 1 square (2 from start), captures diagonally
- **Rook**: Moves horizontally or vertically any distance
- **Knight**: Moves in L-shape (2+1), only piece that can jump
- **Bishop**: Moves diagonally any distance
- **Queen**: Moves horizontally, vertically, or diagonally any distance
- **King**: Moves 1 square in any direction
- **Check**: King is threatened
- **Checkmate**: King is threatened with no legal moves

## 📁 File Structure

```
ajedrez/
├── server.js               # Express server with Socket.IO
├── index.html              # Main application client
├── ajedrez.html            # Alternative chess client
├── config.js               # Frontend configuration (backend URL)
├── package.json            # Project dependencies
├── package-lock.json       # Lock file for dependencies
├── .env.example            # Example environment variables
├── vercel.json             # Static deploy configuration on Vercel
├── DEPLOYMENT.md           # Deployment guide
└── README.md               # This file
```

## 🛠 Technologies Used

- **Backend**: Node.js, Express.js, Socket.IO
- **Frontend**: HTML5, CSS3, JavaScript Vanilla
- **Authentication**: OAuth2 + PKCE (Kick)
- **Communication**: WebSockets (Socket.IO)
- **Cryptography**: Node.js crypto module

## 📡 Socket.IO API

### Client → Server (Emitted Events)

| Event | Parameters | Description |
|--------|-----------|-------------|
| `joinLobby` | `username` | Join lobby with a username |
| `createRoom` | none | Create a new game room |
| `joinRoom` | `roomId`, `isSpectator` | Join an existing room as player or spectator |
| `makeMove` | `roomId`, `move` | Send your chess move |
| `resetGame` | `roomId` | Reset scores and start over |
| `leaveRoom` | `roomId` | Leave the room |
| `getRooms` | none | Request list of available rooms |

### Server → Client (Received Events)

| Event | Data | Description |
|--------|-------|-------------|
| `roomsUpdate` | `{roomId: {...}}` | Updated list of available rooms |
| `roomUpdate` | `{roomId, room, yourRole}` | Room state has changed |
| `userJoined` | `{userId, username}` | A new user joined the lobby |
| `gameStart` | `room` | Game starts with 2 players |
| `playerReady` | `{roomId, readyCount, totalPlayers}` | A player has made their move |
| `bothPlayersReady` | `room` | Both players are ready |
| `moveResult` | `{result, move, fen, scores, gameOver}` | Move result and game state |
| `gameReset` | `{roomId, room}` | Game has been reset |
| `error` | `message` | Error in operation |

## 🔄 Game Flow

1. **Connection**: User connects and enters lobby
2. **Create/Join**: Create a new room or join an existing one
3. **Wait**: If room has 1 player, wait for second player
4. **Game Started**: When there are 2 players, game begins
5. **Moves**: Each player makes chess moves
6. **Validation**: Server validates moves and updates board
7. **Check/Checkmate**: Game detects check and checkmate conditions
8. **Win/Continue**: If someone wins, game ends; otherwise, continue playing

## 📊 Data Structure

### Room
```javascript
{
  id: string,                    // Unique room ID
  players: {
    socketId: {
      username: string,          // Player name
      color: 'white' | 'black',  // Assigned color
      ready: boolean             // Is ready to play?
    }
  },
  spectators: { socketId: username },  // Spectators in the room
  board: string,                 // FEN notation for chess position
  turn: 'white' | 'black',       // Current turn
  status: string,                // 'waiting' | 'playing' | 'finished'
  moves: string[]                 // Move history
}
```

## 🎯 Session Example

1. **Alex** connects and creates a room
   - Room: `room_abc123`, Status: `waiting`
   - Alex is assigned White

2. **Jordan** joins the same room
   - Room: `room_abc123`, Status: `playing` (2 players)
   - Jordan is assigned Black
   - `gameStart` is sent to all

3. **Taylor** joins as spectator
   - Jordan is already "full", Taylor joins as spectator automatically
   - `yourRole: 'spectator'`

4. **Game starts**:
   - White (Alex): e4
   - Black (Jordan): e5
   - Game continues until checkmate

## 🎨 Customization

- **Server Port**: Modify `PORT` in `server.js` (default 3000)
- **Game Rules**: Modify chess logic in `server.js`
- **Styles**: Edit CSS in `index.html`
- **Messages**: Localize and translate strings in the client

## 🐛 Troubleshooting

**Port 3000 is already in use:**
```bash
PORT=3001 npm start
```

**OAuth connection failed:**
- Verify that `KICK_CLIENT_ID` and `KICK_CLIENT_SECRET` are correct
- Confirm that `KICK_REDIRECT_URI` matches your registration on Kick
- Check server logs for more details

**Socket.IO connection issues:**
- Make sure the server is running: `npm start`
- Check browser console for errors
- Verify CORS is correctly configured

## 📝 Important Notes

- Moves are hidden until both players have moved
- Spectators see "?" instead of actual moves
- Server uses PKCE for maximum security in OAuth
- Rooms are automatically deleted when empty
- Standard chess rules apply (en passant, castling, etc.)

## 📝 License

ISC

## 🐛 Additional Troubleshooting

**Can't connect to server:**
- Make sure server is running
- Check `http://localhost:3000` in browser
- Verify firewall settings

**Real-time updates not working:**
- Check browser console for errors
- Ensure Socket.IO is loaded (check Network tab)

## License

Free to use and modify!

## Author

Created with ❤️ for multiplayer gaming

---

**Enjoy the game! 🎮♟️♕♖**
