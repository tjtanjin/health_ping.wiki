# Introduction

<p align="center">
  <img width=300 src="https://raw.githubusercontent.com/tjtanjin/health_ping/master/assets/health_ping.png" />
</p>

**HealthPing** is a lightweight Python package crafted for the sole purpose of performing liveness monitoring. Available on any Python versions >3.0, it is flexible, reliable and simple to use. It adopts the "deadman switch" approach where it regularly sends a "heartbeat" to a monitoring service such as [Healthchecks.io](https://healthchecks.io/). If a "heartbeat" does not arrive within a scheduled period, the service is assumed dead and an alert (e.g. email notification) is then sent out to the service owner. That's a summary of how HealthPing works, so popover to the **[Tutorial section](https://github.com/tjtanjin/health_ping/wiki/Tutorial)** and let's get started!

# Support
Before reaching out for support, users are advised to look through the **[Tutorial section](https://github.com/tjtanjin/health_ping/wiki/Tutorial)** to ensure that they have done the setup correctly. Should one require further assistance, support is primarily provided on **[discord](https://discord.com/invite/X8VSdZvBQY)**. Alternatively, you may also create a github issue although there may be a longer delay in getting a response on github.

# Contribution

For developers looking to contribute, please fork this repository and make your changes within a branch of your own. If you require help with the setup, do reach out to support via **[discord](https://discord.com/invite/X8VSdZvBQY)**. It is also advisable to create an issue or indicate on our discord your interest in working on the project before doing so.