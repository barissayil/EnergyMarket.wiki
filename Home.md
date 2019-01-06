# **Creation of the Message Queues**

## Market is created

Market: creates mq(key=1000)





## Home1 is created


Home1: joins mq(key=1000)

Home1: using mq(key=1000), tells Market that it exists

Market: using mq(key=1000), learns that Home1 exists

Market: creates mq(key=1)

Market: using mq(key=1000), tells Home1 to join mq(key=1)

Home1: using mq(key=1000), learns that it should join mq(key=1)

Home1: joins mq(key=1)

Home1: using mq(key=1), tells Market that it joined mq(key=1)

Market: using mq(key=1), tells Home1 to exit mq(key=1000)

Home1: using mq(key=1), learns that it should exit mq(key=1000)

Home1: exists mq(key=1000)





## Home2 is created



Home2: joins mq(key=1000)

Home2: using mq(key=1000), tells Market that it exists

Market: using mq(key=1000), learns that Home2 exists

Market: creates mq(key=2)

Market: using mq(key=1000), tells Home2 to join mq(key=2)

Home2: using mq(key=1000), learns that it should join mq(key=2)

Home2: joins mq(key=2)

Home2: using mq(key=2), tells Market that it joined mq(key=2)

Market: using mq(key=2), tells Home2 to exit mq(key=1000)

Home2: using mq(key=2), learns that it should exit mq(key=1000)

Home2: exists mq(key=1000)

Market: tells to Home1 that it should create mq(key=12)

Home1: learns that it should create mq(key=12), creates mq(key=12) and tells Market

Market: learns that Home1 created mq(key=12), tells Home2 to join mq(key=12)

Home2: learns that it should join mq(key=12), joins mq(key=12)





## HomeN is created



_N is between 1 and 4 normally, for sure less than 10_

_A<N_


HomeN: joins mq(key=1000)

HomeN: using mq(key=1000), tells Market that it exists

Market: using mq(key=1000), learns that HomeN exists

Market: creates mq(key=N)

Market: using mq(key=1000), tells HomeN to join mq(key=N)

HomeN: using mq(key=1000), learns that it should join mq(key=N)

HomeN: joins mq(key=N)

HomeN: using mq(key=N), tells Market that it joined mq(key=N)

Market: using mq(key=N), tells HomeN to exit mq(key=1000)

HomeN: using mq(key=N), learns that it should exit mq(key=1000)

HomeN: exists mq(key=1000)

Market: tells to HomeA that it should create mq(key=10*A+N=AN)

HomeA: learns that it should create mq(key=AN), creates mq(key=AN) and tells Market

Market: learns that HomeA created mq(key=AN), tells HomeN to join mq(key=AN)

HomeN: learns that it should join mq(key=AN), joins mq(key=AN)












