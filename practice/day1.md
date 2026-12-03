## objective

what was the purpose of today's practical work?

to generate failed login events on my windows 11 endpoint and investigate them using the wazuh dashboard.

## how it done 

first i have locked my windows 11 endpoint by pressing win+L

entered the wrong password many times

entered the right password ( the logs are generated )

opened the ubuntu

entered the password

opened the wazuh login page

entered the wazuh username and password

clicked on the thread hunting option ( the dashboard has been opened)

clicked on the events option

the events logs are there


## what i learnt
how to navigate events

how to see failed login events

how to see sucessfull login events

also know that my ubuntu events also show on dashboard








## tools & technologies

| tools | purpose |

|--------------------|

|  wazuh      | security monitoring and log analysis |

|  windows 11 | test endpoint |

| wazuh agent | endpoint log collection |






## results and findings

Were the events generated ?

 Ans--yes

Did wazuh receive the events ? 

Ans--yes

What event ids did I observe ?

 Ans--
 event id=4624

event id=4625

In which the event id 4624 is successfull login and event id 4625 is failed logins.


What did I understand from the results ?

Ans--when someone tires to login the windows agent collects logs and send it to wazuh manager 









## screenshot and evidence






## progress status
status: in progress / completed 
