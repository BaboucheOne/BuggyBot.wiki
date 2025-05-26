A CI/CD pipeline is a set of instruction that drive the continious integration (CI) and the continus delivery (CD).
When you make a pull request three tasks are created in order to check if your new code comply with the general vision of the project.

# Continuous Integration
## Python Formatter Task
The goal of this task is to check if your code comply with the project formatting. It also check if there is non used code and useless import in the projet.
### How to comply the requirement
You can run the following command in order to remove unused code and/or imports.
```sh
ruff check . --fix
```

>[!TIP]
> `--fix` flag will correct the code for you.

You can run the following command in order to format the code.
```sh
black .
```

## Pytest Task
The goal of this tasks is here to ensure that you've broke nothing during the developement of your task. Be aware, you're only checking what we've done so far. It's a good idea to write new tests for your feature.
### How to comply the requirement
You can run the following command to check tests
```sh
pytest
```

## Build Docker Image Task
The task checks if your new feature does not break the docker's image generation.
### How to comply the requirement
You need to build a local docker image. You can see [readme](https://github.com/BaboucheOne/BuggyBot/blob/main/README.md) for more details.

# Continuous Deployement
## Build & Push Docker Image Task
This task is here to push to [docker hub repository](https://hub.docker.com/repository/docker/baboucheone/buggybot/general) as lastest tag when a new feature is ready on main.

> [!IMPORTANT]
> This task only once main branch is updated


***

# Phylosophy behind CI/CD
Providing a complete CI/CD must in theory always create fully fonctionnal main. That's mean when ever we update the bot from the docker hub, the bot should be able to run in production. We encourage that all future features should comply with existing tests **and ** new ones.

# Tags
Eventhough our CI/CD provide us an always production-ready image of the bot, it is important for us to create [tags/releases](https://github.com/BaboucheOne/BuggyBot/releases) when changes are relevants. Tags are here as a sort of documentation to keep us what have been done in the past.
>[!IMPORTANT]
> Tags are mostly used to define stable version.

## Name a version
We follow the Major.Minor.Patch rule from [Semantic Versioning 2.0.0](https://semver.org/). This is how we've named the version so far
* Major -> When you update you need to do it by hand (Changing DB, discord lib, ...)
* Minor -> When we add a new relevant feature.
* Patch -> When we fix a bug.


# Updating in production
1. Connect via SSH on the server
2. Go the bot directory
3. Use shell script
```sh
./update_buggybot.sh
```
4. Wait for completion. Bot should restart himself.

>[!TIP]
> If the bot update fails, it may be a good idea to take the last tag.