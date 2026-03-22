# Task - account setup 

## Duration
Expected: 20 min

Actual: 15 min 

Date started: Jan 7th 

Date ended: Jan 7th

## Instructions 

* submit issue in the [Student Wiki repo - issuesLinks to an external site.](https://github.com/bcb420-2026/Student-Wiki/issues) with your github name ( You will not be able to do the following until you have been added to the bcb420 repository so please do not submit your issue last minute )
* Set up your Student Wiki Page in the repo that you get added to.
* Start your course journal on your repo wiki.
* Add links to your wiki and repo to the main [Student Wiki pageLinks to an external site.](https://github.com/bcb420-2026/Student-Wiki/wiki)
* download and install [dockerLinks to an external site.](https://www.docker.com/products/docker-desktop)
* create a new image and container from the bcb420 Dockerfile - see - https://hub.docker.com/repository/docker/risserlin/bcb420-base-image
* Document your progress as a new entry in your journal

## Documentation of homework 
* Accepted invites to repo and student group
* Created new Yuxi_Zhang repo and this wiki page
* Linked wiki url to BCB420 repo 
* For more journal entry guidance see wiki page at: https://github.com/bcb420-2026/Yuxi_Zhang/wiki/Basic-course-info-notes

***

# Homework assignment (Journal entry) - Docker

## Duration
Expected: 30 min

Actual: 30 min 

Date started: Jan 7th 

Date ended: Jan 7th

## Instructions 
* Create your own Docker image built from the course base docker image [bcb420-base-imag](https://q.utoronto.ca/(https//hub.docker.com/repository/docker/risserlin/bcb420-base-image)e.
* Add additional libraries to the image:
* [DESeq2Links to an external site.](https://bioconductor.org/packages/release/bioc/html/DESeq2.html)
* [pheatmapLinks to an external site.](https://cran.r-project.org/web/packages/pheatmap/pheatmap.pdf)
* [enrichplotLinks to an external site.](https://bioconductor.org/packages/release/bioc/html/enrichplot.html)
* Create a container with your Docker image
* Use your image to create a basic RNotebook that does the following-
* create a 5 by 10 matrix of random integers
* define column names as cond1, cond2, cond3, cond4, cond5, ctrl1, ctrl2, ctrl3, ctrl4, ctrl5
* define row names as gene1, gene2, gene3 ...
* Compute the fold change for each gene.
* Push your Docker file and your basic RNotebook to your github repo
* Log your progress in your journal

## Documentation of homework assignment 

Verify Docker is installed 
```
docker version
Client:
 Version:           29.1.3
 API version:       1.52
 Go version:        go1.25.5
 Git commit:        f52814d
 Built:             Fri Dec 12 14:48:46 2025
 OS/Arch:           darwin/arm64
 Context:           desktop-linux
```

Since I create a container using the course image during class time, I will skip to the step: Use your image to create a basic RNotebook

1. Created Dockerfile from terminal 
``` 
FROM risserlin/bcb420-base-image:winter2025

RUN R -e "install.packages('BiocManager', repos='http://cran.us.r-project.org')"
RUN R -e "BiocManager::install(c('DESeq2', 'enrichplot', 'pheatmap'))"
```
2. Build the image 
```
docker build -t bcb420-r-image .
```
3. Run the container 
```
docker run -d \
  -e PASSWORD=changeit \
  -p 8787:8787 \
  -v "$(pwd)":/home/rstudio/projects \
  bcb420-r-image
```
4. Opened http://localhost:8787/ on browser, entered login info to start R studio 
5. Created new R project
6. Installed requirements needed for R notebooks 
> In the R console
> ```
> install.packages(
>   c("rmarkdown", "knitr"),
>   repos = "https://cloud.r-project.org"
> )
> ``` 
7. Session → Restart R
8. Implemented matrix in the notebook
9. Knited the notebook 
10. To push to repo nn computer terminal: 
```
git remote set-url origin https://github.com/bcb420-2026/Yuxi_Zhang.git
git add path_to_notebook
git pull origin main --rebase
git push origin main
```

## Conclusions and lessons 
* Need to make sure that Docker is running before attempting to connect to local host
* Open Docker app for troubleshooting and error messages 
* Sometimes localhost link needs to be re-typed 