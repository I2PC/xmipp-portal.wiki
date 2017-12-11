
 <pre>
#!/usr/bin/env python
import log

mylog = log.logpyl('Logs','testlog','off') mylog.add("error","program xxx failed.") mylog.add("warning","file xxxx.img skiped.") mylog.add("command","xmipp_infogeo -i ggg.sel") mylog.printlog() mylog.close() </pre>

-- [[Main.RobertoMarabini]] - 18 Mar 2007
