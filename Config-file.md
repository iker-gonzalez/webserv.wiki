The syntax of the alias directive is as follows:

`location /alias_name/ {`
    `alias /full/path/to/directory/;`
`}`

In this example, requests to URLs that begin with /alias_name/ will be mapped to the /full/path/to/directory/ directory on the file system. This means that if a request is made for /alias_name/image.jpg, Nginx will look for the file /full/path/to/directory/image.jpg and serve it if it exists.