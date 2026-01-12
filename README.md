# Static Component/Dynamic Data Design Architecture

Pure HTML/CSS/JS site demonstrating Webflow Export → Workers → Xano/AI → n8n → GTM/GA4 → UCP data flow.

## 🚀 Quick Start

No build step required! Just open `index.html` in a browser or deploy to any static host.

```bash
# Local development
python3 -m http.server 8000
# or
npx serve .
```

## 📁 File Structure

```
.
├── index.html              # Home page with core principles
├── architecture.html       # Complete data flow architecture
├── llm-guide.html         # OpenAI GPT-4o integration guide
├── prd.html               # Product Requirements Document
├── css/
│   └── main.css           # Vanilla CSS component system
├── js/                    # (Alpine.js loaded from CDN)
└── images/                # Static assets
```

## 🎯 Core Pages

1. **Home** - Overview of static components + dynamic data philosophy
2. **Architecture** - Deployment fork diagram, technology stack, complete data flow
3. **LLM Guide** - Xano + OpenAI integration, prompt engineering, performance optimization
4. **PRD** - Requirements, roadmap, success metrics, technical constraints

## 🛠 Technology Stack

- **Frontend**: Pure HTML5 + CSS3 + Alpine.js (15KB)
- **Edge**: Cloudflare Workers
- **Middleware**: Xano + OpenAI GPT-4o
- **Commerce**: Shopify Meta Objects
- **Automation**: n8n
- **Analytics**: GTM/GA4 + BigQuery
- **Deployment**: Netlify (primary), Cloudflare Pages, GitHub Pages, Vercel, Replit

## 🌐 Deployment

### Netlify (Recommended)

```bash
# Install Netlify CLI
npm install -g netlify-cli

# Deploy
netlify deploy --prod
```

### Cloudflare Pages

```bash
# Push to GitHub, then connect in Cloudflare dashboard
# Build command: (none)
# Publish directory: .
```

### GitHub Pages

```bash
# Push to GitHub repo, enable Pages in Settings
# Source: main branch / root
```

## 📝 Key Features

- ✅ Zero build step - instant deployment
- ✅ Sub-100ms page load on 3G
- ✅ Offline-first with Service Worker support
- ✅ Alpine.js reactive data binding
- ✅ UCP-compliant for AI agent discovery
- ✅ GTM/GA4 event tracking
- ✅ Responsive design, WCAG 2.1 AA accessible

## 🔗 Data Flow

```
User → Service Worker → Cloudflare Worker → Xano + OpenAI
                                              ↓
                                    Shopify Meta Objects
                                              ↓
                                         n8n → BigQuery
                                              ↓
                                    GTM/GA4 Events
                                              ↓
                                    /.well-known/ucp
```

## 📚 Documentation

All pages are self-documenting with inline code examples, ASCII diagrams, and implementation guides.

## 🤝 Contributing

This is a reference architecture. Fork, customize, and adapt to your needs.

## 📄 License

MIT - Use freely for commercial and personal projects.

---

Built with vanilla HTML/CSS/JS - No frameworks, no build step, no complexity.
