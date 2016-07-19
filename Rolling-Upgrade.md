# Rolling Upgrade

This page describes the process of the rolling upgrade. 
The rolling upgrade is a process, on which the nodes of a cluster will be upgraded step by step
without any downtime of the hole system.


The architecture of a customer can look like this:

[[img/rollingUpgrades/architecture.png]]

This picture shows one database and m-Nodes, which should be updated during the rolling upgrade.
The architecture contains also a load balancer, that distributes the requests of the n-Clients to the m-Nodes. Each node stands for a separated camunda engine. In the following table is the process of the rolling upgrade summarized. The table contains also the information of the guarantees, which is given by camunda
and the consequences for the developers and also for the customers.

<table>
 <thead>
  <tr><th>Process</th><th>Guarantees</th><th>Consequences</th></tr>
 </thead>
 <tbody>
  <tr>
    <td>Upgrade Database E. g. from 7.5 to 7.6</td>
    <td>Engine workes with new version of schema!</td>
    <td>Columns, Tables etc. must not deleted or renamed.</td>
  </tr>
  <tr>
    <td>For each Node or group of Nodes:
      <ul>
        <li>disconect node from DB and load balancer</li>
        <li>update node to newer version of camunda engine</li>
        <li>integrate node again in cluster</li>
      </ul>
    </td>
    <td>
      No downtime if node by node is upgraded. 
      Engine of newer/old version can work on process instance with other version.
    </td>
    <td>
      <b>Note:</b> Could be a problem if new reference table was created and old
      engine wants to delete a row. Violation of foreign key constrain could occur.
      <br><br>
      <b>Warning:</b>
      <i>During rolling upgrade no usage of features of the newer version!
      If features are used, behaviour is not defined and not guaranteed!</i>
    </td>
  </tr>
 </tbody>
</table>