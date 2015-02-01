Welcome to the karaf-quartz-xml wiki!

Ideally this project would use the:

    org.quartz.jobs.ee.jms.SendDestinationMessageJob

class to send messages. This works fine from the command line. I can't get it to work in karaf for two reasons:

    1 I couldn't get any of the quartz classloader options to find the job class from the xml file.
    1 I couldn't get quartz to find the org.apache.activemq.jndi.ActiveMQInitialContextFactory class in karaf

So ActiveMQJob is a simplified version of SendDestinationMessageJob which knows about the karaf embedded broker and uses ActiveMQ queue names directly instead of fetching them via JNDI.

A single durable job is pre-created at scheduler start time so that the xml file only needs to contain triggers.

You can add jobs to the xml file as long as you think the class loader will work for you.