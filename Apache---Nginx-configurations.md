## Nginx conf file
```nginx
server {

    listen 80;

    server_name test.com;
    root /var/www/test;
    index index.php index.html;

    location / {
        try_files $uri $uri/ /index.php$is_args$args;
    }

    location ~ (.+)\.(\d+)\.(css|js)$ {
        try_files $uri $1.$3;
    }

}
```

## Apache .htaccess file (put on `public` folder)
```apache
DirectoryIndex index.php index.html

AddDefaultCharset UTF-8

# URL-rewriting
<IfModule mod_rewrite.c>
    RewriteEngine On

    # Template asset function
    RewriteCond %{REQUEST_FILENAME} !-f
    RewriteCond %{REQUEST_FILENAME} !-d
    RewriteRule ^(.+)\.(\d+)\.(js|css)$ $1.$3 [L]

    # Router
    RewriteCond %{REQUEST_FILENAME} !-d
    RewriteCond %{REQUEST_FILENAME} !-f
    RewriteRule .* index.php [QSA,L]
</IfModule>
```