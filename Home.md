# Open Source SMTP Servers

Restore functionality requires using a local instance of an SMTP server.

* [Haraka](https://haraka.github.io/)
  * implementation language: node.js
  * problems: for outgoing mail, it *doesn't* act as a mail store, only as a relay agent.
* [RIMS](https://github.com/y10k/rims)
  * implementation language: Ruby
  * problems:
    * incomplete
    * some non-standard behaviour (e.g. doesn't support renaming INBOX)
* [gen_smtp](https://github.com/Vagabond/gen_smtp)