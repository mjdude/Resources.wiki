# Command Line

* [Check Environment Variables in Ubuntu](http://stackoverflow.com/questions/27935533/is-there-a-way-to-display-node-env-from-the-command-line) 
  * in bash `echo $<environemnt variable name>` e.g. `echo $NODE_ENV`

* [Size of folders](http://unix.stackexchange.com/questions/185764/how-do-i-get-the-size-of-a-directory-on-the-command-line)
`du -sh`

* [Create Symbolic Link](https://ubuntuforums.org/showthread.php?t=1528009)
`cd /usr/local/bin`
`sudo ln -s /usr/local/myprograms/luckybackup_script/lbprofile1 .`

Which will create the link with the same name as the destination file. (If you want to give your link a different name, simply put the name instead of the .

* [How to run .sh files](http://askubuntu.com/questions/38661/how-do-i-run-sh-files)

## Decompressing / Unzip

* [Zip Files](http://askubuntu.com/questions/86849/how-to-unzip-a-zip-file-from-the-terminal)
`unzip file.zip`

* [TAR GZ files extract file](http://askubuntu.com/questions/25347/what-command-do-i-need-to-unzip-extract-a-tar-gz-file)
`tar -xzvf 'filename'`

## Modifying terminals
* [Install iterm2 - updated terminal](https://www.iterm2.com/)
* [Install oh my zsh](http://ohmyz.sh/)
  * This is for syntax highlighting, auto completion and other modifications
  * install zsh syntax highlighting plugin and add to .zshrc file [link](https://github.com/zsh-users/zsh-syntax-highlighting)
  * install zsh autocometion and add to .zshrc file [link](https://github.com/zsh-users/zsh-autosuggestions)
`plugins=(git zsh-autosuggestions zsh-syntax-highlighting)`

* [Install z - for traversing the terminal] (https://github.com/rupa/z)
  * Add to .zshrc file 
`# init z`
`. ~/tools/z.sh`
# Git Commands
* See git history / log
`git log`

* Go back to previous commit (and play in this area)
`git checkout {commit id}`

* Go back to previous commit and commit code from here yb making a new branch
`git commit -b old-state {commit id}`

* Discarding unsaved changes, first stash then drop.
  * Stash : `git stash save --keep-index` 
  * Drop: `git stash drop` 
* [How to revert Git tutorial](https://www.atlassian.com/git/tutorials/undoing-changes)
* [How to revert Git StackOverflow](http://stackoverflow.com/questions/4114095/revert-git-repo-to-a-previous-commit)
* [How to discard unstaged changes](http://stackoverflow.com/questions/52704/how-do-you-discard-unstaged-changes-in-git#12184274)


# Heroku

* Build non master branch on heroku (where 'test' is the branch and 'heroku' is the git remote) `git push heroku test:master`

# Docker

## Resources
* [Remove docker images](http://stackoverflow.com/questions/17665283/how-does-one-remove-an-image-in-docker)
* [Docker tutorial](http://prakhar.me/docker-curriculum/)

## Setup
* Main steps : 
  * Install docker [Setup link](https://docs.docker.com/engine/installation/linux/ubuntulinux/)
  * Add permission for non root user (remember to restart pc after this)
  * Install docker-compose (see below)
* [Link to instructions](https://docs.docker.com/compose/install/) Installing docker-compose (version 1.9) on ubuntu 
`sudo curl -L "https://github.com/docker/compose/releases/download/1.9.0/docker-compose-Linux-x86_64" -o /usr/local/bin/docker-compose`

Apply executable permissions: `chmod +x /usr/local/bin/docker-compose`

* Alternatively if you have permission errors on /usr/local install to another directory and copy it over

`curl -L "https://github.com/docker/compose/releases/download/1.9.0/docker-compose-Linux-x86_64" -o /tmp/docker-compose`

Make docker-compose executable: `chmod +x /tmp/docker-compose`

Then move it into /usr/local/bin: `sudo mv /tmp/docker-compose /usr/local/bin`

## Using Docker
* List docker containers with `docker ps -a`
* List docker images with `docker images`
* Building a docker image in your directory (with a dockerfile in the directory, name can contain tag e.g. name:staging)
`docker build -t <name> .`
 -t <name> is needed to name the image so you can then run it
* Run using `docker run -p PORT:PORT <name>` . where -p specifies the port e.g. -p 3000:3000
* Pushing a docker image use `docker push <name>`
* Delete all stopped containers
`docker rm $( docker ps -q -f status=exited)`
* Delete all dangling (unused) images
`docker rmi $( docker images -q -f dangling=true)`

* To attach yourself back to this container:

 * NEW: `docker exec -it <containerIdOrName> bash`

 * OLD: List all running containers using `sudo docker ps` . Find its ID Use `sudo docker attach [id]` to attach back to its terminal

* Delete docker images and containers (-q returns numerical ids, $ allows for second command)
 * Delete all containers
`docker rm $(docker ps -a -q)`
 * Delete all images
`docker rmi $(docker images -q)`
 * Delete docker networks
`docker network rm $(docker network ls -q)`

* Run services on the same network (e.g. )
`docker run -dp PORT:PORT --net <network_name> --name <name_you_want_on_network> <image_name> `

* [Tag docker images](https://docs.docker.com/engine/getstarted/step_six/#step-1-tag-and-push-the-image)
`docker tag <imageid> <name and tag> `
e.g. `$docker tag b1e4g816d7f4 name/repo:staging`

creates tag staging

or build with staging tag `docker build -t name/repo:tag .`

## Resources (tutorials)
[Docker Tutorial Link](http://prakhar.me/docker-curriculum/)

[Digital Ocean Tutorial](https://www.digitalocean.com/community/tutorials/docker-explained-how-to-containerize-and-use-nginx-as-a-proxy)
 
## Process for adding new service
* Create new service
* Create new docker file
* Update docker-compose to include new service
* Create new docker image (build image)
* Push image to docker hub
* tag docker image (staging / production etc)
* Add git repo access to docker cloud
* Login into docker cloud (not hub) select new image
* Configure automated build for production and staging
* Add SSH_PRIVATE to environment variable
* Save and build
* Update docker cloud stack file (and new service) - add tags
* IF your service has a new node tag (e.g. dashboard ) add it to the node cluster / node 
* Update nginx proxy if service has a endpoint facing the web(e.g. website, rest api) also update DNS setting to point to nginx machine

# Setting up ML environment
* Install miniconda (a stripped down version of anaconda)
[Link](https://conda.io/docs/install/quick.html#miniconda-quick-install-requirements)

# Testing

## Rest API and Webhooks with ngrok

* Install ngrok
* Run your webservice / api 
* call ngrok against the port number of you service you want to test e.g  for service running on 3000 `ngrok http 3000`
* See details stats on the request go to http://localhost:4040 