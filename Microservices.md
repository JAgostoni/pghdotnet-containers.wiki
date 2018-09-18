# Microservices
This repo contains some simplistic services which comprise isolated components of a mythical e-commerce platform.

## The Monolith
For many years we've built web applications on a three-ish tier architecture (front-end, API-/middle-tier, back-end/storage) and we've done this with great success. If it is working for you, keep it that way.  However, here are some common issues you can run into with The Monolith:
* Deployments impact parts of the application I am not changing
* Your "stack" is relatively inflexible, preventing the use of the best tool/platform
* You cannot independently scale individual parts of your application
* Re-use of services (if you can) leads to hesitance to change
* The following things are more difficult: automation, testing, maintenance, and so on ...

