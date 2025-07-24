Scapegoat comes with a CLI tool called `api.sh` located in the root directory.

Each time the model schema is updated, run the tool create and run database migrations and generate any new API and UI routes, if required.

The tool is also run initially to initialize the project. It downloads the dependencies, creates a new database, runs the migration and seed data, creates the routes, config and git repo.