### KeyError: ‘en-us’ when doing a reverse() lookup in urls.py
If your urls.py file contains a reverse() call, that is the reason.  You’re calling reverse before all the urls are loaded and everything is ready.  You need to use reverse_lazy() instead.  
Ref: http://www.boxtricks.com/keyerror-en-us-when-doing-a-reverse-lookup-in-urls-py/