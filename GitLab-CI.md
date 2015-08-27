GitLab CI guide
===============

* GitLab CI docker install guide: https://gitlab.com/gitlab-org/gitlab-ci-multi-runner/blob/master/docs/install/docker.md
* GitLab CI yaml guide: http://doc.gitlab.com/ci/yaml/README.html
* Docker image for GitLab runner: http://github.com/t-sdn/gitlab-ci-box


----

Install GitLab CI runner
------------------------

You have to enter GitLab CI token on GitLab CI runner. GitLab CI web console is at http://localhost:18181/.

* Copy GitLab CI token on Admin -> Runners.
* Run this command on terminal

```
$ docker exec -it gitlab-runner gitlab-runner register
Please enter the gitlab-ci coordinator URL (e.g. http://gitlab-ci.org:3000/):
http://localhost:18181/
Please enter the gitlab-ci token for this runner:
<Your copied token here>
Please enter the gitlab-ci description for this runner:
[06c8c47f317e]: docker-on-millhouse
INFO[0048] b5fbcb73 Registering runner... succeeded
Please enter the executor: ssh, shell, parallels, docker, docker-ssh:
[shell]: docker
Please enter the Docker image (eg. ruby:2.1):
gitlab-ci-box
If you want to enable mysql please enter version (X.Y) or enter latest?

If you want to enable postgres please enter version (X.Y) or enter latest?

If you want to enable redis please enter version (X.Y) or enter latest?

If you want to enable mongo please enter version (X.Y) or enter latest?

INFO[0066] Runner registered successfully. Feel free to start it, but if it's running already the config should be automatically reloaded!
```



Allow other docker images to run test
-------------------------------------

Edit /srv/gitlab-runner/config.toml like this:
```
[runners.docker]
  image = "tsdn/gitlab-ci-box"
  privileged = false
  volumes = ["/cache"]
  allowed_images = ["tsdn/*"]
```

ref: http://doc.gitlab.com/ci/docker/using_docker_images.html#how-to-enable-overwriting


Spawn multi runner
------------------

Edit /srv/gitlab-runner/config.toml like this:

```
[[runners]]
limit = 1 # Change this!
```
