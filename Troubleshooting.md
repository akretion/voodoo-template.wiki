## Docker container is already assigned

Use docker rm -f sha1 to remove the old container, for instance:

```
rvalyi@rvalyi-laptop:~/DEV/voodoo6$ ./ak
assuming shared Odoo directory: /home/rvalyi/.buildout/odoo8
assuming shared eggs directory: /home/rvalyi/.buildout/eggs
Entering Docker warp zone with shareds volumes:
-v /home/rvalyi/DEV/voodoo6:/workspace -v /home/rvalyi/.buildout/odoo8:/.devstep/addons/voodoo/odoo -v /home/rvalyi/.buildout/eggs:/.devstep/addons/voodoo/host_eggs
Odoo will run on port 8069
2014/09/10 10:46:14 Error response from daemon: Conflict, The name voodoo-voodoo6 is already assigned to bfeba10fbc8a. You have to delete (or rename) that container to be able to assign voodoo-voodoo6 to a container again.
rvalyi@rvalyi-laptop:~/DEV/voodoo6$ docker rm -f bfeba10fbc8a
bfeba10fbc8a
```
