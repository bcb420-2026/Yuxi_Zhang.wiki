# LEC 1 
Task: 
* submit issue in the [Student Wiki repo - issuesLinks to an external site.](https://github.com/bcb420-2026/Student-Wiki/issues) with your github name ( You will not be able to do the following until you have been added to the bcb420 repository so please do not submit your issue last minute )
* Set up your Student Wiki Page in the repo that you get added to.
* Start your course journal on your repo wiki.
* Add links to your wiki and repo to the main [Student Wiki pageLinks to an external site.](https://github.com/bcb420-2026/Student-Wiki/wiki)
* download and install [dockerLinks to an external site.](https://www.docker.com/products/docker-desktop)
* create a new image and container from the bcb420 Dockerfile - see - https://hub.docker.com/repository/docker/risserlin/bcb420-base-image
* Document your progress as a new entry in your journal

During class: 
* Downloaded Docker with no issues 
* Used the example from lecture slides (MAC version) and copied onto terminal, waited for a while 
`docker run -e PASSWORD=changeit
-v "$(pwd)":/home/rstudio/projects
-p 8787:8787
risserlin/bcb420-base-image:winter2024-arm64`
* This command launches a container using the bcb420 image