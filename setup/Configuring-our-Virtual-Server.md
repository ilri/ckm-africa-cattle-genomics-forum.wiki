The benefit of using Docker is clearly visible when configuring your development environment. Now that we have the [project cloned to our development machine](Cloning-the-Project) here are the steps need to configure the server.

1. [Go to your project root folder](Common-Tasks#project-root-folder).
2. Issue the following command: `docker-compose up`

**THAT'S IT!**

The project folder contains the `docker-compose.yml` file that defines the containers to use and how they are inter-linked.

```yaml
acgf-wordpress:
  image: wordpress
  links:
    - acgf-mysql:mysql
  ports:
    - 8181:80
  volumes:
    - ~/Projects/wordpress/acgf:/var/www/html
acgf-mysql:
  image: mysql
  environment:
    MYSQL_ROOT_PASSWORD: root
```

The first container uses the official [Wordpress docker image](https://hub.docker.com/_/wordpress/) to setup an environment that is specifically fit for Wordpress sites. This container is linked to a `MySQL` container that it uses to store its data. Again the `MySQL` container is built from the official [MySQL docker image](https://hub.docker.com/_/mysql/).

The `docker-compose up` command takes care of installing these images, creating their derivative containers, linking them and synchronizing our project home folder to the Wordpress container's root web directory. The entry below handles this synchronization.

```yaml
volumes:
  - ~/Projects/wordpress/acgf:/var/www/html
```

Once the `docker-compose up` process finishes you will be able to access the Wordpress site in your browser at `http://localhost:8181`.

 **Next up is a general overview of our [development workflow](Workflow).**
