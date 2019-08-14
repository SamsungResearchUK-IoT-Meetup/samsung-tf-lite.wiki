
This is the demo we want to build looks like this: 

```
input --recordvoice--> .wav --extractfeatures--> ff --> beam-search <-- TFLite(model)
                                                             |
                                                             |
                                                             v
                                                           output
```

The demo MVP is to: use `parecord` for `recordvoice`; x-compile SPL's `decoder` and `TFLite` to ARM; and just dump some text to a (serial-connected) host screen.

We can do more fancy stuff. But the MVP is enough to convince someone that it works. 