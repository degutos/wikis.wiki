
# Docker images

- To search images stored 

        [user@andregonzaga2 ~]$ docker images
         REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE

- To download one image

	   [user@andregonzaga2 ~]$ docker pull hello-world
	   Using default tag: latest
	   latest: Pulling from library/hello-world
	   ca4f61b1923c: Pull complete 
	   Digest: sha256:97ce6fa4b6cdc0790cda65fe7290b74cfebd9fa0c9b8c38e979330d547d22ce1
	   Status: Downloaded newer image for hello-world:latest


- To confirm docker images. Two ways:

		[user@andregonzaga2 ~]$ docker images
		REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
		hello-world         latest              f2a91732366c        4 months ago        1.85kB
		

                [user@andregonzaga1 ~]$ docker image ls
		REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
		localimport         centos6             fbe1d2f83c6c        6 minutes ago       203MB
		centos              6                   26cb1244b171        2 weeks ago         194MB
		myrepo/mycentos     v2                  26cb1244b171        2 weeks ago         194MB
		hello-world         latest              f2a91732366c        4 months ago        1.85kB
		hello-world         linux               f2a91732366c        4 months ago        1.85kB

- To download all images with different TAG's

		[user@andregonzaga2 ~]$ docker pull -a hello-world
		latest: Pulling from library/hello-world
		Digest: sha256:97ce6fa4b6cdc0790cda65fe7290b74cfebd9fa0c9b8c38e979330d547d22ce1
		linux: Pulling from library/hello-world
		Digest: sha256:27f70fe1ab54eebd2569a33f0b86e5db42b8ebda65d0647d8eceb87d34462efd
		nanoserver-1709: Pulling from library/hello-world
		no matching manifest for linux/amd64 in the manifest list entries


- To know the Digest id

		[user@andregonzaga1 ~]$ docker images --digests
		REPOSITORY          TAG                 DIGEST                                                                    IMAGE ID            CR
		EATED             SIZE
		hello-world         latest              sha256:27f70fe1ab54eebd2569a33f0b86e5db42b8ebda65d0647d8eceb87d34462efd   f2a91732366c        4 
		months ago        1.85kB
		hello-world         latest              sha256:97ce6fa4b6cdc0790cda65fe7290b74cfebd9fa0c9b8c38e979330d547d22ce1   f2a91732366c        4 
		months ago        1.85kB
		hello-world         linux               sha256:27f70fe1ab54eebd2569a33f0b86e5db42b8ebda65d0647d8eceb87d34462efd   f2a91732366c        4 
		months ago        1.85kB
		hello-world         linux               sha256:97ce6fa4b6cdc0790cda65fe7290b74cfebd9fa0c9b8c38e979330d547d22ce1   f2a91732366c        4 
		months ago        1.85kB




- Downloading specific image with a specific TAG

		[user@andregonzaga1 ~]$ docker pull centos:6
		6: Pulling from library/centos
		e09ea867b784: Pull complete 
		Digest: sha256:075ebeae382de84b02572f7723a1f664a7c5f5fe05433a2bce575dd8c56c0268
		Status: Downloaded newer image for centos:6
		[user@andregonzaga1 ~]$ docker images
		REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
		centos              6                   26cb1244b171        2 weeks ago         194MB
		hello-world         latest              f2a91732366c        4 months ago        1.85kB
		hello-world         linux               f2a91732366c        4 months ago        1.85kB

- Filtering images by tags. We could also use `since=hello-world`

		[user@andregonzaga1 ~]$ docker images --filter "before=centos:6"
		REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
		hello-world         latest              f2a91732366c        4 months ago        1.85kB
		hello-world         linux               f2a91732366c        4 months ago        1.85kB


- To get entire Image ID instead short one

		[user@andregonzaga1 ~]$ docker images --no-trunc
		REPOSITORY          TAG                 IMAGE ID                                                                  CREATED             SI
		ZE
		centos              6                   sha256:26cb1244b171480b705ab05afda5df29bd077a0703f8ba4431ea3042b6bdbb4d   2 weeks ago         19
		4MB
		hello-world         latest              sha256:f2a91732366c0332ccd7afd2a5c4ff2b9af81f549370f7a19acd460f87686bc7   4 months ago        1.
		85kB
		hello-world         linux               sha256:f2a91732366c0332ccd7afd2a5c4ff2b9af81f549370f7a19acd460f87686bc7   4 months ago        1.
		85kB


- Showing only Container id

		[user@andregonzaga1 ~]$ docker images -q
		26cb1244b171
		f2a91732366c
		f2a91732366c


## Docker search

		[user@andregonzaga1 ~]$ docker search httpd
		NAME                                    DESCRIPTION                                     STARS               OFFICIAL            AUTOMATE
		D
		httpd                                   The Apache HTTP Server Project                  1583                [OK]                
		hypriot/rpi-busybox-httpd               Raspberry Pi compatible Docker Image with a …   40                                      
		centos/httpd                                                                            15                                      [OK]
		centos/httpd-24-centos7                 Platform for running Apache httpd 2.4 or bui…   9                                       
		armhf/httpd                             The Apache HTTP Server Project                  8                                       
		macadmins/netboot-httpd                 use in combination with bruienne/bsdpy          4                                       [OK]
		lolhens/httpd                           Apache httpd 2 Server                           2                                       [OK]
		salim1983hoop/httpd24                   Dockerfile running apache config                2                                       [OK]
		lead4good/httpd-fpm                     httpd server which connects via fcgi proxy h…   1                                       [OK]
		fboaventura/dckr-httpd                  Small footprint http server to use with othe…   1                                       [OK]
		tplatform/aws-linux-httpd24-php71-fpm   aws-linux-httpd24-php71-fpm                     1                                       [OK]
		epflidevelop/os-wp-httpd                WP httpd                                        1                                       [OK]
		rgielen/httpd-image-php5                Docker image for Apache httpd with PHP 5 bas…   1                                       [OK]
		rgielen/httpd-image-simple              Docker image for simple Apache httpd based o…   1                                       [OK]
		dockerpinata/httpd                                                                      0                                       
		trollin/httpd                                                                           0                                       
		manasip/httpd                                                                           0                                       
		publici/httpd                           httpd:latest                                    0                                       [OK]
		manageiq/httpd                          Container with httpd, built on CentOS for Ma…   0                                       [OK]
		fintaffy/fintaffy-httpd                                                                 0                                       
		ppc64le/httpd                           The Apache HTTP Server Project                  0                                       
		tplatform/aws-linux-httpd24-php70       aws-linux-httpd24-php70                         0                                       [OK]
		jbpt/httpd                                                                              0                                       [OK]
		sbutler/pie-httpd                       PIE httpd server                                0                                       
		efrecon/httpd                           A micro-sized httpd. Start serving files in …   0                                       





- Searching by the most useful images - starts 50 or greater

		[user@andregonzaga1 ~]$ docker search --filter stars=50 apache
		NAME                   DESCRIPTION                                     STARS               OFFICIAL            AUTOMATED
		tomcat                 Apache Tomcat is an open source implementati…   1757                [OK]                
		httpd                  The Apache HTTP Server Project                  1583                [OK]                
		cassandra              Apache Cassandra is an open-source distribut…   745                 [OK]                
		maven                  Apache Maven is a software project managemen…   556                 [OK]                
		solr                   Solr is the popular, blazing-fast, open sour…   499                 [OK]                
		eboraas/apache-php     PHP5 on Apache (with SSL support), built on …   136                                     [OK]
		eboraas/apache         Apache (with SSL support), built on Debian      86                                      [OK]
		webdevops/php-apache   Apache with PHP-FPM (based on webdevops/php)    55                                      [OK]



- Filtering by two arguments [stars and is-official]

		[user@andregonzaga1 ~]$ docker search --filter stars=50 --filter is-official=true  apache
		NAME                DESCRIPTION                                     STARS               OFFICIAL            AUTOMATED
		tomcat              Apache Tomcat is an open source implementati…   1757                [OK]                
		httpd               The Apache HTTP Server Project                  1583                [OK]                
		cassandra           Apache Cassandra is an open-source distribut…   745                 [OK]                
		maven               Apache Maven is a software project managemen…   556                 [OK]                
		solr                Solr is the popular, blazing-fast, open sour…   499                 [OK]                
		

- Searching and limiting by TOP 5

		[user@andregonzaga1 ~]$ docker search --limit 05 apache
		NAME                       DESCRIPTION                                     STARS               OFFICIAL            AUTOMATED
		httpd                      The Apache HTTP Server Project                  1583                [OK]                
		eboraas/apache             Apache (with SSL support), built on Debian      86                                      [OK]
		webdevops/php-apache-dev   PHP with Apache for Development (eg. with xd…   49                                      [OK]
		bitnami/apache             Bitnami Apache Docker Image                     36                                      [OK]
		lephare/apache             Apache container                                4                                       [OK]


## Tag and Image

- How to create a new image based on a original one

		[user@andregonzaga1 ~]$ docker images
		REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
		centos              6                   26cb1244b171        2 weeks ago         194MB
		hello-world         latest              f2a91732366c        4 months ago        1.85kB
		hello-world         linux               f2a91732366c        4 months ago        1.85kB

		[user@andregonzaga1 ~]$ docker tag centos:6 mycentos:v1
		[user@andregonzaga1 ~]$ docker images
		REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
		mycentos            v1                  26cb1244b171        2 weeks ago         194MB
		centos              6                   26cb1244b171        2 weeks ago         194MB
		hello-world         latest              f2a91732366c        4 months ago        1.85kB

- Deleting an image. 

		[user@andregonzaga1 ~]$ docker rmi centos:6
		Untagged: centos:6
		Untagged: centos@sha256:075ebeae382de84b02572f7723a1f664a7c5f5fe05433a2bce575dd8c56c0268

		[user@andregonzaga1 ~]$ docker rmi mycentos:v1
		Untagged: mycentos:v1
		Deleted: sha256:26cb1244b171480b705ab05afda5df29bd077a0703f8ba4431ea3042b6bdbb4d
		Deleted: sha256:b8e1028c8444e0f21a6cb070a65e688d28dc3ddac66304166914114472009fdb

>  We could also use `docker image rm centos:6`

- How to get image history

		[user@andregonzaga1 ~]$ docker image history myrepo/mycentos:v2
		IMAGE               CREATED             CREATED BY                                      SIZE                COMMENT
		26cb1244b171        2 weeks ago         /bin/sh -c #(nop)  CMD ["/bin/bash"]            0B                  
		<missing>           2 weeks ago         /bin/sh -c #(nop)  LABEL name=CentOS Base Im…   0B                  
		<missing>           2 weeks ago         /bin/sh -c #(nop) ADD file:451b31a3892e00fcc…   194MB               


## How to backup an image

		[user@andregonzaga1 ~]$ docker image save myrepo/mycentos:v2 > mycentos.custom.tar
		[user@andregonzaga1 ~]$ ls
		Desktop  mycentos.custom.tar  VNCHOWTO  xrdp-chansrv.log

- Deleting an image locally

		[user@andregonzaga1 ~]$ docker image rm myrepo/mycentos:v2
		Untagged: myrepo/mycentos:v2
		[user@andregonzaga1 ~]$ docker images
		REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
		centos              6                   26cb1244b171        2 weeks ago         194MB
		hello-world         latest              f2a91732366c        4 months ago        1.85kB
		hello-world         linux               f2a91732366c        4 months ago        1.85kB

> I also could be `docker rmi myrepo/mycentos:v2`
> It will untag because we have 2 images with the same content. It will delete only when the last one is deleted

## Recovering a saved image. There are 02 ways of doing:

		user@andregonzaga1 ~]$ docker import mycentos.custom.tar localimport:centos6
		sha256:fbe1d2f83c6c5cde275aee531cfb8204b795c071c2c4eed1a84d7e36c9c39f2b
		[user@andregonzaga1 ~]$ docker images
		REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
		localimport         centos6             fbe1d2f83c6c        50 seconds ago      203MB
		centos              6                   26cb1244b171        2 weeks ago         194MB
		hello-world         latest              f2a91732366c        4 months ago        1.85kB
		hello-world         linux               f2a91732366c        4 months ago        1.85kB



		[user@andregonzaga1 ~]$ docker load --input mycentos.custom.tar 
		Loaded image: myrepo/mycentos:v2
		[user@andregonzaga1 ~]$ docker images
		REPOSITORY          TAG                 IMAGE ID            CREATED              SIZE
		localimport         centos6             fbe1d2f83c6c        About a minute ago   203MB
		centos              6                   26cb1244b171        2 weeks ago          194MB
		myrepo/mycentos     v2                  26cb1244b171        2 weeks ago          194MB
		hello-world         latest              f2a91732366c        4 months ago         1.85kB
		hello-world         linux               f2a91732366c        4 months ago         1.85kB

> The `load` way doesn't allow us change the name and tag of the image
> The `import` way does allow us to change the new name and tag of the image


- Deleting images with prune

`docker image prune`
> this delete dangling images 

`docker image prune -a` 
> this delete all images with no container associated with them


## Image Inspect

      [user@andregonzaga1 ~]$ docker image inspect centos:6

- Filtering by specific variable
      [user@andregonzaga1 ~]$ docker image inspect centos:6 --format '{{.ContainerConfig.Hostname}}'

		[user@andregonzaga1 ~]$ docker image inspect centos:6 --format '{{.ContainerConfig}}' 
		{7a7bdf1faaa1   false false false map[] false false false [PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin] [/bin/sh -c #(n
		op)  CMD ["/bin/bash"]] <nil> true sha256:5e740c7ccf3f86d2c9786eaa882264dfb1bdf36cabfc1c05939ca76a62c3a857 map[]  [] false  [] map[name:CentO
		S Base Image vendor:CentOS build-date:20180302 license:GPLv2]  <nil> []}

> Not much useful as we get only the result of variable and not the variable.

To receive the variables and values as a JSON file:

		[user@andregonzaga1 ~]$ docker image inspect centos:6 --format '{{json .ContainerConfig}}' 
		{"Hostname":"7a7bdf1faaa1","Domainname":"","User":"","AttachStdin":false,"AttachStdout":false,"AttachStderr":false,"Tty":false,"OpenStdin":fa
		lse,"StdinOnce":false,"Env":["PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"],"Cmd":["/bin/sh","-c","#(nop) ","CMD [\"/bi
		n/bash\"]"],"ArgsEscaped":true,"Image":"sha256:5e740c7ccf3f86d2c9786eaa882264dfb1bdf36cabfc1c05939ca76a62c3a857","Volumes":null,"WorkingDir":
		"","Entrypoint":null,"OnBuild":null,"Labels":{"build-date":"20180302","license":"GPLv2","name":"CentOS Base Image","vendor":"CentOS"}}

- To display which image is associated to the original one, which one is duplicated

		[user@andregonzaga1 ~]$ docker image inspect centos:6 --format '{{.RepoTags}}'
		[centos:6 myrepo/mycentos:v2]


