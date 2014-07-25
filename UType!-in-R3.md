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
           ret/add: func [
               v1 [self]
               v2
           ][
                print ["v1 + v2"]
           ]
           ret
       ]
     ]
     a1: make apple! []
     a2: make apple! []
     a1 + a2; output "v1 + v2"