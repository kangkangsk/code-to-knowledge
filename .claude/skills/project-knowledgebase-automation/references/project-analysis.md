# Project Analysis Reference

## Existing-doc inventory signals

- `README/`, `docs/`, `design/`, `architecture/`, `knowledgebase/`
- Markdown trees that already describe modules, diagrams, workflows, or onboarding
- Internal design notes that may be more accurate than reconstructing everything from scratch

## Java detection signals

- `pom.xml`, `build.gradle`, `settings.gradle`
- `@SpringBootApplication`
- `@RestController`, `@Controller`, `@Service`, `@Repository`
- `JpaRepository`, `CrudRepository`, `EntityManager`
- `@Entity`, `@Table`, `@Column`
- MyBatis `Mapper` interfaces, XML mappers, `@Mapper`

## Node.js detection signals

- `package.json`, `pnpm-lock.yaml`, `yarn.lock`
- `src/main.ts`, `nest-cli.json`, `@nestjs/*`
- `express()`, `Router()`, `koa`, `fastify`
- `prisma/schema.prisma`
- `sequelize`, `typeorm`, `mongoose`

## Python detection signals

- `pyproject.toml`, `requirements.txt`, `setup.py`, `environment.yml`
- `fastapi`, `uvicorn`, `flask`, `typer`, `click`, `argparse`
- `torch`, `lightning`, `transformers`, `datasets`, `accelerate`, `deepspeed`
- `train.py`, `main.py`, `evaluate/`, `scripts/`, `configs/`
- research / robotics structures such as `model/`, `dataset/`, `deploy/`, `benchmark/`, `policy/`

## Extraction checklist

### Entrypoints

- Main application bootstrap
- HTTP server startup
- Background jobs or schedulers
- CLI entrypoints
- Training entrypoints
- Evaluation / benchmark entrypoints
- Deployment or inference entrypoints

### Application layers

- Controllers or routes
- Services or use-case classes
- DAO, repository, mapper, or model layer
- Entity, DTO, schema, or view model layer
- Config / experiment layer
- Dataset conversion and sample-building layer
- Model / training / evaluation / deployment layer
- Tooling / visualization layer

### Runtime context

- Environment variables
- Config files and profile switching
- Database and cache dependencies
- Message queues, RPC, or third-party APIs
- Checkpoints, artifacts, output directories
- Ports, HTTP payloads, ROS topics, or dataset field mappings
- Required local runtime versions for generated preview tooling

### High-value outputs

- Root README enhancement
- Module-by-module docs
- Request flow sequence diagram
- Entity or schema ER diagram
- Technical debt TODO list
- Runtime reference / command matrix
- Protocol or config contract page
- Existing-doc reuse note and drift warning if docs are copied into a new workspace

## Documentation rules

- State the framework and evidence for the classification.
- Keep docs anchored to concrete files and symbols.
- If schema information is partial, label ER output as inferred.
- Prefer one doc per meaningful module instead of one giant monolith.
- For Python ML / robotics repos, prefer the repo's actual execution layers over web-app terminology.
- If the repo already has handwritten docs, decide whether they are canonical, migrated, or wrapped with navigation, and say so explicitly.
