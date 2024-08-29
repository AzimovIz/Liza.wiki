Connection docs


example:
```yaml
ver: "1.0"
includes: ["path/to/custom/rule.yml"]
rules:
  rule_2:
    senders: [telegram_bot_sender]
    before_ext: [recognize_file_vosk]
    purposes: [voice]
    acceptors: [silero_say_acceptor]
...
```

Keys:
* `ver` - version of connection file
* `includes` - yaml files to load too
* `rules` - list of connection rules