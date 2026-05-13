# TaxRadar

## Commit Message Template

When creating commits for this project, please follow the conventional commit format:

```
<type>(<scope>): <subject>

<body>

<footer>
```

### Commit Types
- `feat`: A new feature
- `fix`: A bug fix
- `docs`: Documentation only changes
- `style`: Changes that do not affect the meaning of the code (white-space, formatting, missing semi-colons, etc)
- `refactor`: A code change that neither fixes a bug nor adds a feature
- `perf`: A code change that improves performance
- `test`: Adding missing tests or correcting existing tests
- `chore`: Changes to the build process or auxiliary tools and libraries such as documentation generation

### Example Commit Messages
```
feat(api): add health check endpoint

Adds a new health check endpoint at /api/health to monitor service status.

Resolves #123
```

```
fix(database): correct PostgreSQL connection string

The database connection was failing due to incorrect URL formatting.
```

```
docs(readme): update setup instructions

Updated the README with clearer instructions for local development setup.
```

TaxRadar is a comprehensive tax tracking and calculation application designed to help individuals and businesses manage their tax obligations efficiently. This monorepo contains both the backend API (FastAPI) and frontend (React) components.

## Project Structure

```
TaxRadar/
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   ├── core/
│   │   │   ├── config.py
│   │   │   ├── database.py
│   │   │   └── logging.py
│   │   └── requirements.txt
│   ├── Dockerfile
│   └── pyproject.toml
├── frontend/
│   ├── src/
│   │   ├── main.tsx
│   │   ├── App.tsx
│   │   └── index.html
│   ├── Dockerfile
│   └── package.json
├── docker-compose.yml
├── .env.example
└── README.md
```

## Getting Started

### Prerequisites

- Docker and Docker Compose
- Node.js (for frontend development, if needed)

### Setup and Startup

1. Clone the repository:
   ```
   git clone https://github.com/your-username/TaxRadar.git
   ```

2. Navigate to the project directory:
   ```
   cd TaxRadar
   ```

3. Copy the example environment file:
   ```
   cp .env.example .env
   ```

4. Start the application with Docker Compose:
   ```
   docker-compose up
   ```

5. Access the application:
   - Frontend: http://localhost:5173
   - Backend API: http://localhost:8000/api/health

### API Endpoints

- **Backend Health Check**: `GET /api/health`
- **Frontend**: Basic page showing TaxRadar and backend health status

## Development

### Backend Development

To develop the backend locally:
1. Navigate to the backend directory: `cd backend`
2. Install dependencies: `pip install -r requirements.txt`
3. Run the development server: `uvicorn app.main:app --reload`

### Frontend Development

To develop the frontend locally:
1. Navigate to the frontend directory: `cd frontend`
2. Install dependencies: `npm install`
3. Run the development server: `npm run dev`

## Contributing

We welcome contributions to TaxRadar! Please follow these steps:

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Contact

For support or questions, please open an issue on the GitHub repository.