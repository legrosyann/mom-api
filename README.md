/mom-api
├── /cmd
│   └── /api
│       └── main.go              # Entry point for the server
├── /internal
│   ├── /config                 # Configuration (env vars, database setup)
│   │   └── config.go
│   ├── /handlers               # HTTP handlers (API endpoints)
│   │   ├── user.go
│   │   └── middleware.go       # Middleware (e.g., CORS, auth)
│   ├── /models                 # Data models/structs
│   │   └── user.go
│   ├── /repository             # Database operations (SQLx queries)
│   │   └── user.go
│   └── /services               # Business logic
│       └── user.go
├── /migrations                 # Database migration files
│   ├── 000001_create_users_table.up.sql
│   └── 000001_create_users_table.down.sql
├── /tests                      # Unit and integration tests
│   ├── handlers
│   │   └── user_test.go
│   └── repository
│       └── user_test.go
├── .env                        # Environment variables (local dev)
├── .gitignore                  # Git ignore file
├── Dockerfile                  # For Fly.io deployment
├── fly.toml                    # Fly.io configuration
├── go.mod                      # Go module file
├── go.sum                      # Go module dependencies
└── README.md                   # Project documentation