
 <pre>
[mcsan@masterha adeno_SPRs_ART+start]$ qstat
Job id              Name             User             Time Use S Queue
---
---------------- ---------------- -------- - ----- 9168.masterha       gamma.pbs        mcsan            00:00:00 R exe-x86_64      9169.masterha       psi_chi.pbs      mcsan                   0 Q exe-x86_64

[mcsan@masterha adeno_SPRs_ART+start]$ showq ACTIVE JOBS-------------------- JOBNAME            USERNAME      STATE  PROC   REMAINING            STARTTIME

9157                gsastre    Running     8  1:23:29:31  Wed Mar 12 11:29:11 9028                sgarcia    Running    10  3:11:17:40  Tue Mar 11 19:17:20 9168                  mcsan    Running     8  4:03:52:15  Wed Mar 12 11:51:55 7406               mpdelara    Running     8  4:20:16:48  Wed Mar 12 08:16:28 8802                mcobian    Running    16 23:19:00:00  Fri Mar  7 12:59:40 8940                sgarcia    Running     8 34:19:48:39  Sun Mar  9 19:48:19 7815                 jmsoto    Running     1 91:19:40:58  Tue Mar  4 07:40:39 8459               mpdelara    Running     1 91:19:40:58  Tue Mar  4 07:40:39 5057               jzdavalos    Running     1 91:19:41:30  Tue Mar  4 07:41:11 5901                jlabbud    Running     1 91:19:41:30  Tue Mar  4 07:41:11 7013                jlabbud    Running     1 91:19:41:30  Tue Mar  4 07:41:11 7106                 jmsoto    Running     1 91:19:41:30  Tue Mar  4 07:41:11 7401                avaldes    Running     4 91:19:41:30  Tue Mar  4 07:41:11 7434                ogalvez    Running     4 91:19:41:30  Tue Mar  4 07:41:11 7898               rprosmiti    Running     4 91:19:41:30  Tue Mar  4 07:41:11 7916               jasanchez    Running     1 91:19:41:30  Tue Mar  4 07:41:11 8148               mlsenent    Running     4 91:19:41:30  Tue Mar  4 07:41:11 8199                 jmsoto    Running     1 91:19:41:30  Tue Mar  4 07:41:11 8202                 jmsoto    Running     1 91:19:41:30  Tue Mar  4 07:41:11 8329               rherrero    Running     1 91:19:41:30  Tue Mar  4 07:41:11 8462               jmmartin    Running     1 91:19:58:39  Tue Mar  4 07:58:20 8469               jmmartin    Running     1 91:20:05:22  Tue Mar  4 08:05:03 7047                 jmsoto    Running     1 91:20:40:30  Tue Mar  4 08:40:11 7808                 jmsoto    Running     1 91:20:40:30  Tue Mar  4 08:40:11 8735               fnajarro    Running    20 94:02:29:55  Thu Mar  6 14:29:36 8755                 agsaez    Running     1 94:07:25:27  Thu Mar  6 19:25:08 8756                 agsaez    Running     1 94:07:26:29  Thu Mar  6 19:26:10 8759                 agsaez    Running     1 94:07:31:40  Thu Mar  6 19:31:21 8760                 agsaez    Running     1 94:07:32:42  Thu Mar  6 19:32:23 8763                 agsaez    Running     1 94:07:47:41  Thu Mar  6 19:47:22 8764                 agsaez    Running     1 94:07:49:14  Thu Mar  6 19:48:55 8766                 agsaez    Running     1 94:07:50:16  Thu Mar  6 19:49:57 8767                 agsaez    Running     1 94:07:51:18  Thu Mar  6 19:50:59 8781               jsacristan    Running    12 94:22:18:16  Fri Mar  7 10:17:57 8782               jsacristan    Running    12 94:23:30:36  Fri Mar  7 11:30:17 8866                ogalvez    Running     4 95:05:19:21  Fri Mar  7 17:19:02 8936               jcconesa    Running    12 96:02:29:33  Sat Mar  8 14:29:14 8943                elozano    Running     1 96:03:52:34  Sat Mar  8 15:52:15 8944                elozano    Running     1 96:03:54:38  Sat Mar  8 15:54:19 8946                elozano    Running     1 96:04:04:27  Sat Mar  8 16:04:08 8947                elozano    Running     1 96:04:07:33  Sat Mar  8 16:07:14 8984               mpdelara    Running     1 97:11:59:14  Sun Mar  9 23:58:55 9006               egarrido    Running     1 98:00:53:12  Mon Mar 10 12:52:53 9072               rbernardello    Running     1 98:10:36:01  Mon Mar 10 22:35:42 9073               rbernardello    Running     1 98:10:44:17  Mon Mar 10 22:43:58 9090               smartinez    Running     1 99:00:21:09  Tue Mar 11 12:20:50 9151               ialkorta    Running     4 99:19:47:20  Wed Mar 12 07:47:01 9152               ialkorta    Running     4 99:19:48:53  Wed Mar 12 07:48:34 9155               smartinez    Running     4 99:22:11:29  Wed Mar 12 10:11:10

49 Active Jobs     177 of  296 Processors Active (59.80)

IDLE JOBS---------------------- JOBNAME            USERNAME      STATE  PROC     WCLIMIT            QUEUETIME

8502               mlsenent       Idle     4 99:23:59:59  Tue Mar  4 14:28:12 8503               mlsenent       Idle     4 99:23:59:59  Tue Mar  4 14:28:39 8799                 pgomez       Idle     8 99:23:59:59  Fri Mar  7 12:47:54 8891               ctabares       Idle    16 37:12:00:00  Fri Mar  7 18:18:16 8989               pdeandres       Idle     4 99:23:59:59  Mon Mar 10 09:15:29 9089               ctabares       Idle    12 37:12:00:00  Tue Mar 11 12:19:26 9108               pordejon       Idle    15 37:12:00:00  Tue Mar 11 14:31:04 9141               rdominguez       Idle     4 99:23:59:59  Tue Mar 11 18:06:47 9169                  mcsan       Idle     8  4:04:00:00  Wed Mar 12 11:52:37

9 Idle Jobs

BLOCKED JOBS---------------- JOBNAME            USERNAME      STATE  PROC     WCLIMIT            QUEUETIME

7917               jasanchez       Idle     1 99:23:59:59  Tue Feb 26 12:11:21 8348               empriego       Idle     2 99:23:59:59  Mon Mar  3 10:42:04 8738               empriego       Idle     2 99:23:59:59  Thu Mar  6 15:57:12 8905               jsacristan       Idle     8 99:23:59:59  Fri Mar  7 19:04:09 9078               empriego       Idle     2 99:23:59:59  Tue Mar 11 10:41:55 9088                gsastre       Idle     8  1:12:00:00  Tue Mar 11 12:15:24 9153               ialkorta       Idle     4 99:23:59:59  Wed Mar 12 10:08:37 9154               ialkorta       Idle     4 99:23:59:59  Wed Mar 12 10:09:25

Total Jobs: 66   Active Jobs: 49   Idle Jobs: 9   Blocked Jobs: 8

[mcsan@masterha adeno_SPRs_ART+start]$ checkjob 9169

checking job 9169

State: Idle Creds:  user:mcsan  group:cnb  class:exe-x86_64  qos:long [[WallTime]]: 00:00:00 of 4:04:00:00 [[SubmitTime]]: Wed Mar 12 11:52:37   (Time Queued  Total: 00:07:34  Eligible: 00:07:34)

Total Tasks: 8

Req[0] [[TaskCount]]: 8  Partition: ALL Network: [NONE]  Memory >= 0  Disk >= 0  Swap >= 0 Opsys: [NONE]  Arch: [NONE]  Features: [NONE]

IWD: [NONE]  Executable:  [NONE] Bypass: 0 [[StartCount]]: 0 [[PartitionMask]]: [ALL] Flags:       RESTARTABLE

PE:  8.00 [[StartPriority]]:  0 job cannot run in partition DEFAULT (idle procs do not meet requirements : 0 of 8 procs found) idle procs: 172  feasible procs:   0

Rejection Reasons: [Class        :   25][CPU          :    5][State        :   15]

</pre>

Generally, when resources are fully utilised and jobs are queued, the queued jobs will be considered "blocked", waiting for resources to become available. "Idle" jobs are those waiting for specific resources, such as a particular node.

-- [[Main.RobertoMarabini]] - 12 Mar 2008
