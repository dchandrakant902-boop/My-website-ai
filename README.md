# My Website AI 🚀

A powerful integration between **Hostinger Horizon** and **Claude AI** for intelligent website deployment, management, and optimization.

## 🎯 Features

- **🤖 Claude AI Integration**: Leverage AI for intelligent deployment decisions, code optimization, and guidance
- **🌐 Hostinger Horizon Integration**: Seamlessly deploy and manage your website on Hostinger
- **📊 Smart Orchestration**: Automated multi-step deployment with real-time monitoring
- **💡 AI-Powered Assistance**: Get recommendations for optimization and best practices
- **📈 Deployment History**: Track all your deployments and their outcomes

## 🚀 Quick Start

### 1. Installation

```bash
git clone https://github.com/dchandrakant902-boop/My-website-ai.git
cd My-website-ai
npm install
```

### 2. Get API Keys

**Claude AI:**
- Visit [Anthropic Console](https://console.anthropic.com)
- Create API key from the dashboard

**Hostinger:**
- Log in to [Hostinger Dashboard](https://www.hostinger.com/dashboard)
- Go to Settings → API Tokens
- Create new API key

### 3. Configure Environment

```bash
cp .env.example .env
```

Edit `.env` with your credentials:
```env
CLAUDE_API_KEY=sk-ant-xxxxxxxxxxxxx
HOSTINGER_API_KEY=your_key_here
HOSTINGER_DOMAIN=yourdomain.com
HOSTINGER_ACCOUNT_EMAIL=your-email@example.com
NODE_ENV=production
```

### 4. Run

```bash
npm start
```

## 📚 Documentation

See [INTEGRATION_GUIDE.md](./INTEGRATION_GUIDE.md) for:
- Detailed setup instructions
- Complete API reference
- Usage examples
- Troubleshooting guide
- Security best practices

## 📁 Project Structure

```
src/
├── services/
│   ├── claudeAI.js           # Claude AI API integration
│   └── hostingerAPI.js       # Hostinger API integration
├── integrations/
│   └── deploymentOrchestrator.js  # Deployment coordination
└── index.js                   # Entry point

config/
└── hostinger-claude.config.js # Configuration settings
```

## 🔧 Usage Examples

### Deploy Your Website

```javascript
const { deploymentOrchestrator } = require('./src');

const config = {
  domain: 'mysite.com',
  framework: 'React',
  environment: 'production',
  source: 'https://github.com/user/repo',
  buildCommand: 'npm run build',
  outputDirectory: 'build'
};

await deploymentOrchestrator.orchestrateDeployment(config);
```

### Get AI Code Optimization

```javascript
const { claudeAI } = require('./src');

const optimizations = await claudeAI.optimizeCode(
  'function add(a, b) { return a + b; }',
  'javascript'
);
console.log(optimizations);
```

### Query Your Hostinger Account

```javascript
const { hostingerAPI } = require('./src');

const accountInfo = await hostingerAPI.getAccountInfo();
const domainInfo = await hostingerAPI.getDomainInfo('yourdomain.com');
```

## 🛡️ Security

- ✅ Environment variables for sensitive data
- ✅ `.env` file in `.gitignore` by default
- ✅ No hardcoded credentials
- ✅ Regular API key rotation recommended

## 📊 What's Included

- ✅ Claude AI Service Module
- ✅ Hostinger API Service Module
- ✅ Deployment Orchestrator
- ✅ Environment Configuration
- ✅ Package Dependencies
- ✅ Comprehensive Documentation
- ✅ Security Best Practices

## 🤝 Next Steps

1. **Install dependencies**: `npm install`
2. **Set up your API keys** in `.env`
3. **Read the full guide**: See [INTEGRATION_GUIDE.md](./INTEGRATION_GUIDE.md)
4. **Deploy your first website!**

## 📖 Resources

- [Claude AI Documentation](https://docs.anthropic.com)
- [Hostinger API Docs](https://support.hostinger.com)
- [Integration Guide](./INTEGRATION_GUIDE.md)

## 📝 License

MIT License - You're free to use this in your projects!

---

**Made with ❤️ for web developers**
