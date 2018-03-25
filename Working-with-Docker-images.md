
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


- To confirm docker images

		[user@andregonzaga2 ~]$ docker images
		REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
		hello-world         latest              f2a91732366c        4 months ago        1.85kB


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


