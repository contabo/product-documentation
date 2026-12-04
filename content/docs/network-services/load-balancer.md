---
title: "Load Balancer"
description: "Contabo Load Balancer: distributes traffic across your servers over HTTP, HTTPS, TCP and TLS, with automatic HTTPS certificates and up to 10 backend servers."
lead: "Distributes incoming traffic across your servers, managed in the Control Panel and API."
date: 2026-11-29
lastmod: 2026-12-04
draft: false
weight: 50
toc: true
---

## Overview

The Contabo Load Balancer receives traffic on its own IPv4 address and distributes it across the backend servers you add to it. Point your domain or clients to the Load Balancer address instead of the backend server.

---

## Availability

| Aspect | Details |
|---|---|
| **Location** | Lauterbourg (EU) |
| **Backend servers** | Your own Contabo servers: VPS, VDS and Dedicated Servers |
| **Per customer** | One |
| **Service level** | No SLA during Labs |
| **Management** | Control Panel and API |

---

## Protocols

| Protocol | Function | Requirements |
|---|---|---|
| **HTTP** | Distributes web requests. Default port 80 | At least one backend server |
| **HTTPS** | Distributes web requests and terminates TLS. The certificate is issued and renewed automatically once DNS checks are passing. Optional redirect from HTTP (port 80) to HTTPS | At least one hostname that points to the Load Balancer IP address |
| **TCP** | Distributes any TCP connection, for example a database | A port. No hostnames and no redirect. Ports 19000 to 19003 cannot be used |
| **TLS** | Passes encrypted traffic through unchanged. The Load Balancer holds no certificate; visitors see the certificate of your server | A port. Hostnames are optional: with hostnames only those names are accepted, without hostnames all traffic is let through. Every server needs a valid certificate |

---

## Configuration

- **Algorithm:** round robin (each server in turn) or least connections (the server with the fewest open connections first).
- **Backend servers:** up to 10 per Load Balancer, added by the IPv4 address of a server in your account. A backend port can be set per server. Servers of other customers cannot be added, and IPv6 addresses are not accepted.
- **Hostnames:** up to 16 per Load Balancer (HTTPS and TLS).
- **Redirect:** HTTPS only. Requests on port 80 are redirected to HTTPS with status 308. A plain HTTP request to the HTTPS port of the Load Balancer is not redirected; that port accepts only TLS.
- **Changes:** everything except the location and the IP address can be changed. A change replaces the whole configuration, so settings that are not submitted return to their defaults.
- **Server health:** a backend server that fails five times in a row is paused for about 30 seconds and then tried again. This detects servers that refuse connections or return errors. It does not detect a server that accepts a connection and then fails inside it.
- **Server changes:** when a server gets a new main IPv4 address, the Load Balancer switches to the new address automatically and keeps the port. When a server is deleted or moved to another customer, it is removed from the Load Balancer; the Load Balancer itself stays.

---

## HTTPS Certificates and DNS

- You set the DNS records for your hostnames so that they point to the Load Balancer IPv4 address. This also applies to domains hosted at Contabo.
- Until all DNS has finished propagating, the status is Waiting for DNS and no certificate is ordered. The check repeats automatically, and setup continues usually within about 5 minutes after the DNS records are correct.
- Port 80 must be reachable from the internet for the certificate to be issued.
- When the hostnames change, names that already work keep working until all new names resolve.

---

## Statuses

| Status | Meaning |
|---|---|
| **Pending** | Being set up or changed. Every change puts the Load Balancer back to Pending until it is applied. For HTTPS, the certificate is also issued in this state |
| **Waiting for DNS** | HTTPS only: the hostnames do not point to the Load Balancer yet |
| **Active** | Serving traffic |
| **Suspended** | Switched off, for example because an abuse complaint was not answered in time or because of a late payment. It cannot be changed while suspended |

If it stays Pending for more than 30 minutes, check the status of your backend servers and the configuration of the Load Balancer, such as ports, hostnames and DNS. Reconfigure the Load Balancer if needed.

---

## Limitations & Notes

These are limitations of the Labs release. We are looking for customer feedback on the Load Balancer; the feedback link is available in the Control Panel in the areas where the Load Balancer is used.

- Not available in Labs: sticky sessions, WebSocket, HTTP/2, PROXY protocol, UDP, IPv6 servers, and customer-defined (active) health checks.
- A Load Balancer without servers answers HTTP and HTTPS requests with error 500 and closes TCP and TLS connections.
