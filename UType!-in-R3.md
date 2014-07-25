**This is not implemented yet, just a braindump**
# What is utype!
utype! is a datatype that can be customized, it contains a bunch of specifial functions, including all actions. As make is also an action!, utype! can also be used to create a new datatype, which makes it a meta-datatype!.

    apple!: make utype! [
      make: func [
          spec
          /local ret
       ][
           ret: make utype! spec
           ret/type: self
           ret
       ]
     ]