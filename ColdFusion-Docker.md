## Docker Tips

This has taken a lot of tinkering to get a feel for. Some general practices I've learned for now:

### Trash your app image when you need a base image upgrade 🗑️

Whenever you need to pull a new base image for your setup, be it via a Dockerfile or `docker-compose.yml`, trash the Docker container AND image for your application via Docker Desktop. I can't tell you how many times I thought the latest images were being pulled, and they weren't. You can confirm by clicking the container in question (or drilling down to it in a Docker Compose setup). You should be able to see the terminal and what information has printed in the bootstrapping process. If you don't see the versions you expect, trash your underlying image. You should always see Docker pull down a new image when you pull a new version. If you don't see this, it's using an older image.

## ColdFusion Container Tips

* Make sure to clear `WEB-INF` classes between image pulls — these get cached at the root level and can prevent an app from starting up as expecting when the underlying version of ColdFusion changes.