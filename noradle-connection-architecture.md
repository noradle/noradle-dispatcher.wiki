

```text
 {{browser}}  -----------(http)-------------->  {{noradle-http}} ---
http client                                   /                      \
     \--------(http)-> {{proxy(nginx)}} -----/              {{noradle-dispatcher}} <------ {{oracle}}  
                              \----(SCGI)---->  {{noradle-scgi}} ----/ /
                               \---(FCGI)---->  {{noradle-fcgi}} -----/
```