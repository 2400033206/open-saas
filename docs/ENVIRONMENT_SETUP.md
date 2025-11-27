# Environment Setup Guide for Open SaaS Development

This guide provides step-by-step instructions for setting up your development environment to work on the Open SaaS project.

## Prerequisites

Before starting, ensure you have the following installed:

- **Node.js** (v16.x or higher)
  - Download from [nodejs.org](https://nodejs.org)
  - Verify installation: `node --version` and `npm --version`

- **Git**
  - Download from [git-scm.com](https://git-scm.com)
  - Verify installation: `git --version`

- **Wasp** (Wasp framework for React + Node.js)
  - Installation: `curl -sSL https://get.wasp-lang.dev | sh`
  - Verify installation: `wasp version`

- **PostgreSQL** (for database)
  - Download from [postgresql.org](https://www.postgresql.org)
  - Minimum version 11.x

## Setup Instructions

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/open-saas.git
cd open-saas
```

### 2. Install Dependencies

```bash
npm install
```

This installs all Node.js dependencies for both client and server.

### 3. Set Up Environment Variables

Create a `.env.server` file in the project root:

```bash
cp .env.server.example .env.server
```

Edit `.env.server` and fill in required values:

```env
DATABASE_URL=postgresql://user:password@localhost:5432/open_saas_dev
JWT_SECRET=your-secret-key-here
WASP_WEB_CLIENT_URL=http://localhost:3000
WASP_SERVER_URL=http://localhost:3001
```

### 4. Set Up Database

```bash
# Create database
wasp db reset

# Run migrations
wasp db migrate-dev
```

### 5. Start Development Server

```bash
wasp start
```

This starts both the React client (http://localhost:3000) and Node.js server (http://localhost:3001).

## Troubleshooting

### Port Already in Use

If ports 3000 or 3001 are already in use:

```bash
# Kill process on port 3000 (macOS/Linux)
sudo lsof -ti:3000 | xargs kill -9
```

### Database Connection Issues

- Verify PostgreSQL is running: `psql postgres`
- Check DATABASE_URL in .env.server
- Ensure PostgreSQL user has proper permissions

### Wasp Installation Issues

- Update Wasp: `wasp update`
- Check Wasp documentation: [docs.wasp-lang.dev](https://docs.wasp-lang.dev)

## IDE Setup

### VS Code Extensions (Recommended)

- Wasp Extension - For Wasp file syntax highlighting
- Prettier - Code formatter
- ESLint - Code quality
- Thunder Client / REST Client - For API testing

## Next Steps

- Review [CONTRIBUTING.md](../CONTRIBUTING.md) for contribution guidelines
- Check out the [project structure documentation](./PROJECT_STRUCTURE.md)
- Read [testing documentation](./TESTING.md) for running tests
