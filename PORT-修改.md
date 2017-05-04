### 修改port 18010
> vi /home/edx/edx-ficus.3-0/apps/edx/conf/httpd-vhosts.conf

`Listen 18010`

`<VirtualHost *:18010>`

    `Include "/home/edx/edx-ficus.3-0/apps/edx/conf/httpd-cms.conf"`

`</VirtualHost>`


### 修改port 8080
> vi /home/edx/edx-ficus.3-0/apps/edx/conf/httpd-vhosts.conf

`<VirtualHost *:8080>`
    `ServerName 127.0.0.1`
    `ServerAlias *`

    
    `Include "/home/edx/edx-ficus.3-0/apps/edx/conf/httpd-lms.conf"`
`</VirtualHost>`

> vi /home/edx/edx-ficus.3-0/apache2/conf/httpd.conf

`Listen 8080`