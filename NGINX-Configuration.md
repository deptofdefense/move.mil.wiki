Customized [NGINX](http://nginx.org) configuration can be found in [`.ebextensions/nginx.config`](https://github.com/deptofdefense/move.mil/blob/master/.ebextensions/nginx.config). [AWS Elastic Beanstalk](https://aws.amazon.com/elasticbeanstalk/) (our orchestration service) recognizes this configuration file during a deployment and acts based on the rules outlined therein. For more on `.ebextensions`, see [Advanced Environment Customization with Configuration Files](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/ebextensions.html).

Our NGINX customization modifies several NGINX configuration files:

- `/etc/nginx/mime.types`: Update NGINX's mime type definitions using [h5bp/server-configs-nginx](https://github.com/h5bp/server-configs-nginx) as a starting point.
- `/etc/nginx/nginx.conf`: Our tweaked NGINX configuration file, also based on h5bp/server-configs-nginx.
- `/etc/nginx/conf.d/move-mil.conf`: Custom configuration specific to the Move.mil application.
- `/etc/nginx/conf.d/redirects.conf`: HTTP redirects for requests to old pages that exist on the new site.

The configuration file also adds a pre-deploy hook at `/opt/elasticbeanstalk/hooks/appdeploy/pre/99_remove_default_nginx_configuration.sh`. This file removes `.conf` files in `/etc/nginx/conf.d` (other than our own), removes `etc/nginx/extras`, and finally removes itself.