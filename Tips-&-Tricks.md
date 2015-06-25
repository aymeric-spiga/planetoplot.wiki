* To make the map empty (for instance to map only wind vectors) set the maximum transparency with `-H 0`
~~~
pp.py diagfired.nc -t 0.9 -z 120 -v ps -B vishires -i u -j v -H 0
~~~

* [script] To change the thickness of countours: change the global `ppplot` variable `cline`
~~~
ppplot.cline = 0.8 # default is 0.55
~~~

