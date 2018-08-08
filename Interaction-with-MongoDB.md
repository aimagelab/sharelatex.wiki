## View active users' emails

```
sudo docker exec -it mongo bash
mongoexport -h localhost:27017 -d sharelatex -c users -f email --type=csv > /sharelatex-emails.csv
exit
```

and copy data to 'local' volume (root folder in the following example)
```
sudo docker cp <mongo container id>:/sharelatex-emails.csv /sharelatex-emails.csv
```
The file `/sharelatex-emails.csv` will contain desired data.

