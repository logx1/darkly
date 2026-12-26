# Darkly — Web Security Learning Project

Darkly is a hands-on web security project built around a deliberately vulnerable web application. The goal is to identify security weaknesses in the local training environment, understand their impact, and document safer design practices. Use the materials only with the authorized lab instance.

## Vulnerability types covered

### Broken Access Control (IDOR)

An insecure direct object reference occurs when an application accepts an object identifier but fails to check whether the signed-in user is allowed to access that object. This can expose another user's private information. See [1_Broken_Access_Control](1_Broken_Access_Control/).

### Insecure Password Reset

A password-reset flow is insecure when its reset token is predictable or not properly verified. An attacker may be able to reset another user's password and take over the account. Reset tokens should be random, single-use, short-lived, and delivered through a verified channel. See [2_upprotected_Reset_password](2_upprotected_Reset_password/).

## Project layout

- Each numbered challenge directory contains its explanation, a local lab script, and the challenge flag.
- The `Resources` directories contain screenshots documenting the findings.

This repository currently documents two vulnerability examples; it is not a complete catalogue of web security issues.
