A remote-monad packet is the unit of transportation for remote monad computations. The `send` function compiles our monads into packets, sending them for remote evaluation.

Here are the packets, parametrized by commands and procedures.

### Weak Packet

A weak packet is either a command or procedure.

````.haskell
data WeakPacket (c :: *) (p :: * -> *) (a :: *) where
   Command   :: c   -> WeakPacket c p ()
   Procedure :: p a -> WeakPacket c p a
````

### Strong Packet

A strong packet is either list of command, terminated by an optional procedure.

````.haskell
data StrongPacket (c :: *) (p :: * -> *) (a :: *) where
   Command   :: c -> StrongPacket c p b -> StrongPacket c p b
   Procedure :: p a                     -> StrongPacket c p a
   Done      ::                            StrongPacket c p ()
````








