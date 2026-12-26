---
name: dns-and-shell
tier: featured
order: 9
when: Oct to Nov 2025
status:
  - { text: 'CodeCrafters', tone: muted }
tech: [C++, UDP sockets, POSIX]
links:
  - { label: dns repo, href: 'https://github.com/eschmechel/codecrafters-dns-server-cpp' }
  - { label: shell repo, href: 'https://github.com/eschmechel/codecrafters-shell-cpp' }
highlights:
  - The DNS server parses packets by hand, compressed names included, and forwards queries over UDP
  - The shell runs programs with fork and exec, and handles quoting and output redirection
verified: false
source: general resume (2026-12-26); checked against codecrafters-dns-server-cpp at 62491b2 and codecrafters-shell-cpp at 7d6fa62, 2026-12-26
---

A DNS forwarder and a shell, both written in C++.
