# 需要
ubuntu-16.04.2 (我VM安裝的iOS ubuntu-16.04.2-server-amd64.iso)
假設預設帳號為edx

### 安裝

> `wget https://bitnami.com/redirect/to/146915/bitnami-edx-ficus.3-0-linux-x64-installer.run`

> `chmod 755 bitnami-edx-ficus.3-0-linux-x64-installer.run`

> `./bitnami-edx-ficus.3-0-linux-x64-installer.run` 
會設定一組帳號與密碼，需要記住，之後在管理介面時可輸入
密碼部分還可以使用在mongodb與mysql服務上，這兩個服務帳號為root

### 測試

    http://localhost:8080 ： lms(student)

    http://localhost:18010 ： cms（teacher）

    http://localhost:8080/admin ： admin（admin）

### 操作
`cd edx-ficus.3-0`

開啟服務

`./ctlscript.sh start`

關閉服務

`./ctlscript.sh stop`

重新開啟服務

`./ctlscript.sh restart`

連接mysql
 `sudo mysql/bin/mysql -uroot -p`

連接mongodb
 `sudo mongodb/bin/mongo admin --username root -p`

### 改語系為正體中文


找到 /home/edx/edx-ficus.3-0/apps/edx/edx-platform/lms/envs/common.py 關於 i18n 的設定

`vi /home/edx/edx-ficus.3-0/apps/edx/edx-platform/lms/envs/common.py`
> LANGUAGE_CODE = 'zh-tw'

找到 /home/edx/edx-ficus.3-0/apps/edx/conf/lms.env.json 關於 i18n 的設定

`vi /home/edx/edx-ficus.3-0/apps/edx/conf/lms.env.json`
>  "LANGUAGE_CODE": "zh-tw",

找到 /home/edx/edx-ficus.3-0/apps/edx/edx-platform/cms/envs/common.py 關於 i18n 的設定

`vi /home/edx/edx-ficus.3-0/apps/edx/edx-platform/cms/envs/common.py`
> LANGUAGE_CODE = 'zh-tw'

找到 /home/edx/edx-ficus.3-0/apps/edx/conf/cms.env.json 關於 i18n 的設定

`vi /home/edx/edx-ficus.3-0/apps/edx/conf/cms.env.json`
>  "LANGUAGE_CODE": "zh-tw",

複製/home/edx/edx-ficus.3-0/apps/edx/edx-platform/conf/locale/zh-CN為zh-TW

去除/home/edx/edx-ficus.3-0/apps/edx/edx-platform/conf/locale/zh_TW/LC_MESSAGES中django.mo與djangojs.mo兩個文件   
 
翻譯jango.js與djangojs.js文件為中文

安裝轉換器
> sudo apt install gettext

將.po檔案編譯成.mo檔
> cd /home/edx/edx-ficus.3-0/apps/edx/edx-platform/conf/locale/zh_TW/LC_MESSAGES

> msgfmt -o django.mo django.po

> msgfmt -o djangojs.mo djangojs.po

重新開啟服務
> `/home/edx/edx-ficus.3-0/ctlscript.sh restart`


### 其他注意事項
如果要提供mysql與mongodb可讓外部服務連線，需要先去除binding

//編輯mysql設定

> vi edx-ficus.3-0/mysql/my.cnf

//註解 bind 127.0.0.1

> #bind-address 127.0.0.1

//建立對外連線帳號edx 密碼edx,權限全開

> CREATE USER 'edx'@'%' IDENTIFIED BY 'edx';

> GRANT ALL ON \*.\* TO 'edx '@'%' IDENTIFIED BY 'edx' WITH GRANT OPTION;

> FLUSH PRIVILEGES;






//編輯mongodb 設定

> vi edx-ficus.3-0/mongodb/mongodb.conf

//註解 bind 127.0.0.1

> #bind_ip = 127.0.0.1

//重新啟動

> ./ctlscript.sh restart mongodb




