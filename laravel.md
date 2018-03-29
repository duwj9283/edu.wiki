```base
server {
	listen 9090;
	listen [::]:9090;

	root /home/debian/www/web-admin/public;

	server_name _;

	location / {
		try_files $uri $uri/ /index.php?$query_string;
	}
	location ~ .php$ {
		try_files $uri =404;
		fastcgi_split_path_info ^(.+.php)(/.+)$;
		#include snippets/fastcgi-php.conf;
		# With php5-cgi alone:
		#fastcgi_pass 127.0.0.1:9000;
		# With php5-fpm:
		fastcgi_pass unix:/var/run/php/php7.0-fpm.sock;
		fastcgi_index index.php;
		fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
		include fastcgi_params;
	}
}
```