Run backend through Docker:
1. In DataParsing repo, `docker-compose up --build` to build dependencies and parse data.
> * Can leave out `--build` if dependencies have not changed
> * `docker-compose up -d db` starts db without parsing
2. In Backend repo, `docker-compose up --build` to build dependencies and run REST API.
> * Can leave out `--build` if dependencies have not changed