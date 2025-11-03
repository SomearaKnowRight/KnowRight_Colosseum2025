# KnowRight

**Zero-Knowledge KYC on Solana** — Verify once, prove anywhere.

KnowRight is a privacy-preserving identity verification platform that enables users to create reusable zero-knowledge proofs of their credentials. Share proofs, not personal data.

[![Built on Solana](https://img.shields.io/badge/Built%20on-Solana-14F195?style=flat&logo=solana)](https://solana.com)

## 🌟 Features

- **🔐 Zero-Knowledge Proofs**: Verify facts about yourself without revealing underlying personal data
- **🔒 Privacy-First**: Your data never leaves your device—GDPR compliant by design
- **♻️ Reusable Credentials**: Verify once, use everywhere
- **⚡ Built on Solana**: Fast, secure, and decentralized blockchain infrastructure
- **🎨 Modern UI**: Beautiful, responsive interface with dark mode support
- **👤 Individual & Business**: Separate flows for users and businesses
- **🔗 Easy Sharing**: Share proofs via links or QR codes

## 🚀 Getting Started

### Prerequisites

- Node.js (v18 or higher)
- npm or yarn
- Solana wallet (e.g., Phantom, Solflare)

### Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/KnowRight.git
cd KnowRight
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

The app will be available at `http://localhost:5173`

### Build for Production

```bash
npm run build
```

## 🎯 How It Works

1. **Connect Your Wallet** — Connect your Solana wallet to get started
2. **Create Your Profile** — Enter your information (stays on your device)
3. **Generate ZK Proofs** — Create zero-knowledge proofs that verify facts without revealing data
4. **Share Proofs** — Share your proofs with businesses via link or QR code

## 🛠️ Tech Stack

- **Frontend**: React 18, TypeScript
- **Build Tool**: Vite
- **Styling**: Tailwind CSS
- **UI Components**: Radix UI
- **Routing**: React Router
- **Blockchain**: Solana
- **State Management**: React Hooks
- **Icons**: Lucide React
- **Charts**: Recharts
- **Forms**: React Hook Form

## 📱 Application Routes

### Public Routes
- `/` - Landing page
- `/role-selection` - Choose individual or business
- `/connect-wallet` - Wallet connection
- `/create-profile` - Profile creation
- `/select-proofs` - Proof selection
- `/proof-generation` - Generate ZK proofs

### Individual Routes
- `/dashboard` - User dashboard
- `/credentials` - Manage credentials
- `/share` - Share proofs
- `/activity` - View activity history
- `/settings` - Account settings

### Business Routes
- `/business-onboarding` - Business registration
- `/start-verification` - Initiate verification
- `/verification-result` - View verification results
- `/admin` - Admin panel

## 🎨 Design

The design was originally created in Figma: [KnowRight Web App Design](https://www.figma.com/design/IhhAvrQMsMZg24cvi4Bztk/KnowRight-Web-App-Design)

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License.

## 🔗 Links

- [Figma Design](https://www.figma.com/design/IhhAvrQMsMZg24cvi4Bztk/KnowRight-Web-App-Design)
- [Solana Documentation](https://docs.solana.com/)

## 💬 Support

For support, please open an issue in the GitHub repository.

---

Built with ❤️ using Solana blockchain technology

