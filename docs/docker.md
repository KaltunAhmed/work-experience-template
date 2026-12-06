# Docker in 10 minutes

You don't need to know any of this to get started. Just **install Docker and check it works** (section 2). Read the rest when you get to the Docker ticket.

## 1. What is Docker, and why do we use it?

Imagine you bake a cake at home and want a friend to make exactly the same cake. You could send the recipe, but their oven is different, they're missing an ingredient, and theirs comes out wrong.

Docker is like sending a **lunchbox with the finished cake already inside**. It packages your app *and* everything it needs to run (Python, the libraries, your code) into one box that behaves the same on your laptop, your colleague's laptop and an AWS server.

Two words to learn:

| Word | Meaning | Analogy |
|---|---|---|
| **Image** | A packaged, read-only snapshot of your app and its environment | The recipe and ingredients, frozen |
| **Container** | A running copy of an image | The cake, made from that recipe, ready to eat |

You build **one image** and can run **many containers** from it.

## 2. Install Docker and check it works

1. Download **Docker Desktop** from <https://www.docker.com/products/docker-desktop/> and install it. On a Mac with an Intel chip, pick **Mac with Intel chip** on the download page (not Apple silicon).
   - If it complains that your version of macOS is too old, tell your mentor.
   - On a work laptop you may need admin approval. Ask your mentor if it won't install.
2. Open Docker Desktop and wait until it says it's running.
3. In a terminal, run:

```bash
docker --version
docker run hello-world
```

If you see "Hello from Docker!", you're done. If not, tell your mentor. It's very common to need a restart or a setting changed, and it isn't your fault.

## 3. What is nginx?

Your site is only files: HTML, CSS, JavaScript and JSON. Something has to hand those files to a browser when it asks for them. On your laptop, `npm run dev` does that. On a real server we use **nginx** (say "engine-x"), a small, fast web server whose only job is to serve files.

Our container will be nginx with your site's files inside it.

## 4. A Dockerfile is the recipe

A `Dockerfile` is a text file of instructions for building an image. For our site it's about this long (don't copy it, you'll write your own in ticket 08 and work out what each line does):

```dockerfile
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/
COPY css /usr/share/nginx/html/css
COPY js /usr/share/nginx/html/js
COPY data /usr/share/nginx/html/data
```

In plain English: start from a tiny image that already has nginx installed, then copy my site into the folder nginx serves files from.

You'll also want a `.dockerignore` file listing things that shouldn't be copied into the image, such as `node_modules` and `tests`.

## 5. The five commands you need

```bash
docker build -t station-info .                       # make an image from the Dockerfile
docker run -d -p 8080:80 --name site station-info    # start a container
docker ps                                                # list running containers
docker logs site                                         # see what nginx printed
docker stop site                                         # stop it
```

What `-p 8080:80` means: "connect port 8080 on my computer to port 80 inside the container". nginx listens on port 80 inside the container, so after running this you open <http://localhost:8080>. Without `-p`, the site runs but you can't reach it from your browser.

## 6. Things you can ignore this week

Volumes, Docker Compose, networks, multi-stage builds, Docker Hub accounts. You'll meet them later.

## Handy links

- Docker's own "Get started": <https://docs.docker.com/get-started/>
- The official nginx image: <https://hub.docker.com/_/nginx>
