# Clash on Somnia ⚔️

**Clash on Somnia** is a real-time strategy game built on the **Somnia Blockchain**, featuring village building, army training, and PvP battles. It leverages **Somnia Data Streams** to store game events and chat history directly on-chain, enabling a truly decentralized and reactive gaming experience.

## 🌟 Key Features

### 🏰 Village Management
- **Build & Upgrade**: Construct Gold Mines, Elixir Collectors, Barracks, and Defenses.
- **Resource Economy**: Manage Gold and Elixir production to grow your village.
- **Real-time Construction**: Buildings take time to construct and upgrade.

### ⚔️ Real-time Battles
- **Army Training**: Train troops like Barbarians, Archers, Giants, and Wall Breakers.
- **Strategic Deployment**: Deploy troops in real-time to attack enemy villages.
- **Smart AI**: Troops use A* pathfinding and target prioritization (e.g., Giants target defenses).
- **Destruction Physics**: Watch buildings crumble and walls shatter.

### 🔗 Somnia Integration
- **SIWE Authentication**: Sign-In with Ethereum using your Somnia Testnet wallet.
- **On-Chain Data**: Critical game events are streamed to the Somnia Blockchain.
- **Zero-Gas Experience**: Optimized for Somnia's high-throughput, low-cost network.

---

## 📡 Somnia Data Streams Integration

This project demonstrates the power of **Somnia Data Streams (SDS)** by turning on-chain data into live, structured streams. Instead of traditional databases for everything, we use SDS for:

1.  **Global Chat**: Immutable, censorship-resistant chat history.
2.  **Battle Results**: Verifiable proof of battle outcomes and loot.

### 🔄 Workflow: How It Works

#### 1. Global Chat Flow
Messages are signed by the backend and streamed to the Somnia Network. The frontend polls these streams to display the chat, ensuring all history is decentralized.

```ascii
[User] 
  │
  ▼
[Frontend UI] ──(HTTP POST)──▶ [Backend API]
                                    │
                                    ▼
                             [SomniaService]
                                    │
                                    ▼
                           (Encodes & Signs)
                                    │
                                    ▼
                         [Somnia Data Stream]
                         (Schema: GlobalChat)
                                    │
                                    │ ◀──(Polls Stream)── [Frontend Hook]
                                    │                       (useSomniaChat)
                                    ▼
                             [Chat Display]
```

#### 2. Battle Result Verification
When a battle ends, the result is cryptographically signed and published to a dedicated stream. This creates an on-chain record of every battle, stars earned, and resources looted.

```ascii
[Battle Engine] ──(Battle End)──▶ [BattleSessionManager]
                                         │
                                         ▼
                                  [SomniaService]
                                         │
                                         ▼
                                (Encodes Result)
                               (Stars, Loot, IDs)
                                         │
                                         ▼
                              [Somnia Data Stream]
                             (Schema: BattleResult)
```

---

## 🛠️ Technical Stack

- **Frontend**: Next.js, TailwindCSS, Pixi.js (Rendering), RainbowKit (Wallet), Wagmi/Viem.
- **Backend**: NestJS, Socket.io (Real-time events), Drizzle ORM (PostgreSQL).
- **Blockchain**: Somnia Testnet, `@somnia-chain/streams` SDK.

## 🚀 Getting Started

### Prerequisites
- Node.js 18+
- PostgreSQL
- Somnia Testnet Wallet (Metamask)

### Installation

1.  **Clone the repository**
    ```bash
    git clone https://github.com/yourusername/clash-on-somnia.git
    cd clash-on-somnia
    ```

2.  **Setup Backend**
    ```bash
    cd backend
    npm install
    # Copy .env.example to .env and fill in details
    npm run db:push
    npm run start:dev
    ```

3.  **Setup Frontend**
    ```bash
    cd frontend
    npm install
    # Copy .env.example to .env and fill in details
    npm run dev
    ```

4.  **Play!**
    Visit `http://localhost:3000`, connect your wallet, and start building!

---

## 🏆 Hackathon Track: Somnia Data Streams

This project was built for the **Somnia Data Streams Mini Hackathon**. It showcases:
- **Functional Prototype**: A complete game loop (Build -> Train -> Battle).
- **SDS Integration**: Real-world usage of streams for chat and battle logs.
- **Somnia Testnet**: Fully deployed and interactive on the testnet.

### 4. Frontend Setup

Open a new terminal and navigate to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Create environment file:

```bash
cp .env.example .env.local
```

Edit `.env.local` if needed:

```env
NEXT_PUBLIC_API_URL=http://localhost:3001/api
```

Start the development server:

```bash
npm run dev
```

The frontend should now be running on http://localhost:3000

## Usage

1. Open http://localhost:3000 in your browser
2. Click "Connect wallet" to create a new account and use SIWE to sign in
3. Your village will be created automatically with:
   - Initial resources
   - A Town Hall building etc

## License

MIT License

## Acknowledgments

- Inspired by Clash of Clans
- Built with modern web technologies
