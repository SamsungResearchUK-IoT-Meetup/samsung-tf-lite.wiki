
This is the demo we want to build looks like this: 

```
input --record--> .wav --extractfeatures--> ff --> beam-search <-- TFLite(model)
                                                         |
                                                         |
                                                         v
                                                      output
```

The demo MVP is to: use `parecord` for `recordvoice` (R18 already has this); x-compile SPL's `decoder` (this gives us both `extractfeatures` and `beam-search`) and `TFLite` to ARM (`TFLite` already done); and just dump some text to a (serial-connected) host screen for `output`. 

We can do more fancy stuff. But the MVP is enough to convince someone that it works. 