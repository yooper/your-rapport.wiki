### Using API Keys & Mustache Templating in Your Rapport Discovery Plugins

This page explains why and how to use API keys in Discovery Plugins so they can be reused and shared without hard-coding secrets. 

##### Why use API keys (and stop hard-coding parameters)?
* Hard-coding API keys, org IDs, or tenant URLs into a plugin:
* Leaks secrets (plugins get copied, logged, committed).
* Forks configs (each user edits Discovery Plugins differently).
* Prevents automation (CI/CD and bundlers can’t inject values).

##### Using API-key placeholders with Mustache templating:
* Keeps plugins portable (one Discovery Plugin works for everyone).
* Centralizes secrets (users store them once in Your Rapport’s configuration).
* Allows easy rotation (update the key in one place).
* Supports multi-env (switch to {{WebHost}} for env base URL, etc.).

##### The mental model
* Discovery Plugin contains templates like {{ApiKey}}, {{WebHost}}, {{OrgId}}.
* At runtime, Your Rapport renders the plugin using Mustache with a configuration object (per user/environment).
* The result is a concrete request (URL, headers, body) with no secrets baked into the plugin file.

##### Mustache
[Mustache](https://www.google.com/search?q=Mustache+render+tutorial) is a robust templating library that provides a lot of utility. 



