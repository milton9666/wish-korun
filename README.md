# Wish Korun - Personalized Wish Generator

A full-stack web application for generating personalized wishes and greetings for any occasion using DeepSeek API.

## Features

- 🎉 **21 Predefined Occasions** - Birthday, Eid, New Year, Christmas, Wedding, Anniversary, and more
- ✨ **Wish Generation** - Generate personalized wishes with DeepSeek API (includes emojis automatically)
- 📝 **64 Ready-Made Templates** - Pre-written wishes organized by category (formal, casual, funny, heartfelt)
- 🔗 **Shareable Links** - Create public links to share wishes with friends
- 📱 **Social Sharing** - Share directly to WhatsApp, Facebook, Twitter
- ⭐ **Favorites** - Save your favorite wishes for quick access
- 🎨 **Custom Occasions** - Create and manage your own custom occasions
- 👤 **User Authentication** - Secure OAuth-based authentication
- 🔐 **Admin Panel** - Full admin dashboard for managing users and wishes
- 📊 **Wish History** - Track all generated wishes with filtering options

## Tech Stack

- **Frontend**: React 19, TypeScript, TailwindCSS 4, tRPC, Shadcn/ui
- **Backend**: Node.js, Express, tRPC, DeepSeek API, MySQL, Drizzle ORM

## Prerequisites

- Node.js 22.x or higher
- pnpm 10.x or higher
- MySQL 8.0+ or TiDB Cloud
- DeepSeek API key (https://platform.deepseek.com/)

## Installation

\`\`\`bash
# Install dependencies
pnpm install

# Set up database
pnpm db:push

# Seed data
npx tsx server/seedOccasions.mjs
npx tsx server/seedTemplates.mjs
npx tsx server/createAdmin.mjs

# Run development server
pnpm dev
\`\`\`

## Environment Variables

Create a \`.env\` file:

\`\`\`env
DATABASE_URL=mysql://user:password@host:port/database
DEEPSEEK_API_KEY=your_api_key
JWT_SECRET=your_jwt_secret
\`\`\`

## Admin Access

- URL: \`/admin/login\`
- Username: \`admin\`
- Password: \`admin123\` (change after first login!)

## License

MIT
