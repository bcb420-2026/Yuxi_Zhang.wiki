# During class: 
* Downloaded Docker with no issues 
* Used the example from lecture slides (MAC version) and copied onto terminal, waited for a while 
```
docker pull risserlin/bcb420-base-image:winter2026-arm64
```

```
docker run -e PASSWORD=changeit
-v "$(pwd)":/home/rstudio/projects
-p 8787:8787__
risserlin/bcb420-base-image:winter2024-arm64
```

* This command launches a container using the bcb420 image

***


