# JVM Opcodes

## Table

| Mnemonic     | Opcode | Description                                        |
|--------------|--------|----------------------------------------------------|
| nop          | 0x00   | No operation                                       |
| aconst_null  | 0x01   | Push null onto the operand stack                   |
| iconst_m1    | 0x02   | Push int constant -1 onto the operand stack        |
| iconst_0     | 0x03   | Push int constant 0 onto the operand stack         |
| iconst_1     | 0x04   | Push int constant 1 onto the operand stack         |
| iconst_2     | 0x05   | Push int constant 2 onto the operand stack         |
| iconst_3     | 0x06   | Push int constant 3 onto the operand stack         |
| iconst_4     | 0x07   | Push int constant 4 onto the operand stack         |
| iconst_5     | 0x08   | Push int constant 5 onto the operand stack         |
| lconst_0     | 0x09   | Push long constant 0 onto the operand stack        |
| lconst_1     | 0x0A   | Push long constant 1 onto the operand stack        |
| fconst_0     | 0x0B   | Push float constant 0 onto the operand stack       |
| fconst_1     | 0x0C   | Push float constant 1 onto the operand stack       |
| fconst_2     | 0x0D   | Push float constant 2 onto the operand stack       |
| dconst_0     | 0x0E   | Push double constant 0 onto the operand stack      |
| dconst_1     | 0x0F   | Push double constant 1 onto the operand stack      |
| bipush       | 0x10   | Push byte onto the operand stack                   |
| sipush       | 0x11   | Push short onto the operand stack                  |
| ldc          | 0x12   | Push item from runtime constant pool                |
| ldc_w        | 0x13   | Push item from runtime constant pool (wide index)   |
| ldc2_w       | 0x14   | Push long or double from runtime constant pool      |
| iload        | 0x15   | Load int from local variable                       |
| lload        | 0x16   | Load long from local variable                      |
| fload        | 0x17   | Load float from local variable                     |
| dload        | 0x18   | Load double from local variable                    |
| aload        | 0x19   | Load reference from local variable                 |
| iload_       | 0x1A   | Load int from local variable <n>                   |
| lload_       | 0x1B   | Load long from local variable <n>                  |
| fload_       | 0x1C   | Load float from local variable <n>                 |
| dload_       | 0x1D   | Load double from local variable <n>                |
| aload_       | 0x1E   | Load reference from local variable <n>             |
| iaload       | 0x2E   | Load int from array                                |
| laload       | 0x2F   | Load long from array                               |
| faload       | 0x30   | Load float from array                              |
| daload       | 0x31   | Load double from array                             |
| aaload       | 0x32   | Load reference from array                          |
| baload       | 0x33   | Load byte or boolean from array                    |
| caload       | 0x34   | Load char from array                               |
| saload       | 0x35   | Load short from array                              |
| istore       | 0x36   | Store int into local variable                      |
| lstore       | 0x37   | Store long into local variable                     |
| fstore       | 0x38   | Store float into local variable                    |
| dstore       | 0x39   | Store double into local variable                   |
| astore       | 0x3A   | Store reference into local variable                |
| istore_      | 0x3B   | Store int into local variable <n>                  |
| lstore_      | 0x3C   | Store long into local variable <n>                 |
| fstore_      | 0x3D   | Store float into local variable <n>                |
| dstore_      | 0x3E   | Store double into local variable <n>               |
| astore_      | 0x3F   | Store reference into local variable <n>            |
| iastore      | 0x4F   | Store into int array                               |
| lastore      | 0x50   | Store into long array                              |
| fastore      | 0x51   | Store into float array                             |
| dastore      | 0x52   | Store into double array                            |
| aastore      | 0x53   | Store into reference array                         |
| bastore      | 0x54   | Store into byte or boolean array                   |
| castore      | 0x55   | Store into char array                              |
| sastore      | 0x56   | Store into short array                             |
| pop          | 0x57   | Pop the top operand stack value                    |
| pop2         | 0x58   | Pop the top one or two operand stack values        |
| dup          | 0x59   | Duplicate the top operand stack value              |
| dup_x1       | 0x5A   | Duplicate the top operand stack value and insert underneath the second value down  |
| dup_x2       | 0x5B   | Duplicate the top operand stack value and insert underneath the third value down   |
| dup2         | 0x5C   | Duplicate the top one or two operand stack values (two-word value)  |
| dup2_x1      | 0x5D   | Duplicate the top one or two operand stack values (two-word value) and insert underneath the second value down  |
| dup2_x2      | 0x5E   | Duplicate the top one or two operand stack values (two-word value) and insert underneath the third value down  |
| swap         | 0x5F   | Swap the top two operand stack values              |
| iadd         | 0x60   | Add int                                            |
| ladd         | 0x61   | Add long                                           |
| fadd         | 0x62   | Add float                                          |
| dadd         | 0x63   | Add double                                         |
| isub         | 0x64   | Subtract int                                       |
| lsub         | 0x65   | Subtract long                                      |
| fsub         | 0x66   | Subtract float                                     |
| dsub         | 0x67   | Subtract double                                    |
| imul         | 0x68   | Multiply int                                       |
| lmul         | 0x69   | Multiply long                                      |
| fmul         | 0x6A   | Multiply float                                     |
| dmul         | 0x6B   | Multiply double                                    |
| idiv         | 0x6C   | Divide int                                         |
| ldiv         | 0x6D   | Divide long                                        |
| fdiv         | 0x6E   | Divide float                                       |
| ddiv         | 0x6F   | Divide double                                      |
| irem         | 0x70   | Remainder int                                      |
| lrem         | 0x71   | Remainder long                                     |
| frem         | 0x72   | Remainder float                                    |
| drem         | 0x73   | Remainder double                                   |
| ineg         | 0x74   | Negate int                                         |
| lneg         | 0x75   | Negate long                                        |
| fneg         | 0x76   | Negate float                                       |
| dneg         | 0x77   | Negate double                                      |
| ishl         | 0x78   | Shift left int                                     |
| lshl         | 0x79   | Shift left long                                    |
| ishr         | 0x7A   | Arithmetic shift right int                         |
| lshr         | 0x7B   | Arithmetic shift right long                        |
| iushr        | 0x7C   | Logical shift right int                            |
| lushr        | 0x7D   | Logical shift right long                           |
| iand         | 0x7E   | Bitwise AND int                                    |
| land         | 0x7F   | Bitwise AND long                                   |
| ior          | 0x80   | Bitwise OR int                                     |
| lor          | 0x81   | Bitwise OR long                                    |
| ixor         | 0x82   | Bitwise XOR int                                    |
| lxor         | 0x83   | Bitwise XOR long                                   |
| iinc         | 0x84   | Increment local variable by constant               |
| i2l          | 0x85   | Convert int to long                                |
| i2f          | 0x86   | Convert int to float                               |
| i2d          | 0x87   | Convert int to double                              |
| l2i          | 0x88   | Convert long to int                                |
| l2f          | 0x89   | Convert long to float                              |
| l2d          | 0x8A   | Convert long to double                             |
| f2i          | 0x8B   | Convert float to int                               |
| f2l          | 0x8C   | Convert float to long                              |
| f2d          | 0x8D   | Convert float to double                            |
| d2i          | 0x8E   | Convert double to int                              |
| d2l          | 0x8F   | Convert double to long                             |
| d2f          | 0x90   | Convert double to float                            |
| i2b          | 0x91   | Convert int to byte                                |
| i2c          | 0x92   | Convert int to char                                |
| i2s          | 0x93   | Convert int to short                               |
| lcmp         | 0x94   | Compare long                                       |
| fcmpl        | 0x95   | Compare float                                      |
| fcmpg        | 0x96   | Compare float                                      |
| dcmpl        | 0x97   | Compare double                                     |
| dcmpg        | 0x98   | Compare double                                     |
| ifeq         | 0x99   | Branch if int comparison succeeds (==)             |
| ifne         | 0x9A   | Branch if int comparison succeeds (!=)             |
| iflt         | 0x9B   | Branch if int comparison succeeds (<)              |
| ifge         | 0x9C   | Branch if int comparison succeeds (>=)             |
| ifgt         | 0x9D   | Branch if int comparison succeeds (>)              |
| ifle         | 0x9E   | Branch if int comparison succeeds (<=)             |
| if_icmpeq    | 0x9F   | Branch if int comparison succeeds (==)             |
| if_icmpne    | 0xA0   | Branch if int comparison succeeds (!=)             |
| if_icmplt    | 0xA1   | Branch if int comparison succeeds (<)              |
| if_icmpge    | 0xA2   | Branch if int comparison succeeds (>=)             |
| if_icmpgt    | 0xA3   | Branch if int comparison succeeds (>)              |
| if_icmple    | 0xA4   | Branch if int comparison succeeds (<=)             |
| if_acmpeq    | 0xA5   | Branch if references are equal                     |
| if_acmpne    | 0xA6   | Branch if references are not equal                 |
| goto         | 0xA7   | Branch always                                     |
| jsr          | 0xA8   | Jump subroutine                                    |
| ret          | 0xA9   | Return from subroutine                            |
| tableswitch  | 0xAA   | Access jump table by index and jump               |
| lookupswitch | 0xAB   | Access jump table by key match and jump           |
| ireturn      | 0xAC   | Return int from method                            |
| lreturn      | 0xAD   | Return long from method                           |
| freturn      | 0xAE   | Return float from method                          |
| dreturn      | 0xAF   | Return double from method                         |
| areturn      | 0xB0   | Return reference from method                      |
| return       | 0xB1   | Return void from method                           |
| getstatic    | 0xB2   | Get static field from class                       |
| putstatic    | 0xB3   | Set static field in class                         |
| getfield     | 0xB4   | Fetch field from object                           |
| putfield     | 0xB5   | Set field in object                               |
| invokevirtual| 0xB6   | Invoke instance method                            |
| invokespecial| 0xB7   | Invoke instance method (superclass initialization, private methods, constructors) |
| invokestatic | 0xB8   | Invoke class (static) method                      |
| invokeinterface| 0xB9  | Invoke interface method                           |
| invokedynamic| 0xBA   | Invoke dynamic method                             |
| new          | 0xBB   | Create new object                                 |
| newarray     | 0xBC   | Create new array                                  |
| anewarray    | 0xBD   | Create new array of reference                     |
| arraylength  | 0xBE   | Get length of array                               |
| athrow       | 0xBF   | Throw exception or error                          |
| checkcast    | 0xC0   | Check whether object is of given type             |
| instanceof   | 0xC1   | Determine if object is of given type              |
| monitorenter | 0xC2   | Enter monitor for object                          |
| monitorexit  | 0xC3   | Exit monitor for object                           |
| wide         | 0xC4   | Extend local variable index by additional bytes   |
| multianewarray| 0xC5  | Create new multidimensional array                 |
| ifnull       | 0xC6   | Branch if reference is null                       |
| ifnonnull    | 0xC7   | Branch if reference is not null                   |
| goto_w       | 0xC8   | Branch always (wide index)                        |
| jsr_w        | 0xC9   | Jump subroutine (wide index)                      |
| breakpoint   | 0xCA   | Reserved for breakpoint support                   |
| impdep1      | 0xFE   | Reserved for implementation-dependent operations   |
| impdep2      | 0xFF   | Reserved for implementation-dependent operations   |

## Example

```java
public class Example {
    public static void main(String[] args) {
        int a = 10;
        int b = 20;
        int sum = add(a, b);
        System.out.println("Sum: " + sum);
    }
    
    public static int add(int a, int b) {
        return a + b;
    }
}
```

`javap -c Example.class`

```
Compiled from "Example.java"
public class Example {
  public Example();
    Code:
       0: aload_0
       1: invokespecial #1                  // Method java/lang/Object."<init>":()V
       4: return

  public static void main(java.lang.String[]);
    Code:
       0: bipush        10
       2: istore_1
       3: bipush        20
       5: istore_2
       6: iload_1
       7: iload_2
       8: invokestatic  #2                  // Method add:(II)I
      11: istore_3
      12: getstatic     #3                  // Field java/lang/System.out:Ljava/io/PrintStream;
      15: new           #4                  // class java/lang/StringBuilder
      18: dup
      19: invokespecial #5                  // Method java/lang/StringBuilder."<init>":()V
      22: ldc           #6                  // String Sum:
      24: invokevirtual #7                  // Method java/lang/StringBuilder.append:(Ljava/lang/String;)Ljava/lang/StringBuilder;
      27: iload_3
      28: invokevirtual #8                  // Method java/lang/StringBuilder.append:(I)Ljava/lang/StringBuilder;
      31: invokevirtual #9                  // Method java/lang/StringBuilder.toString:()Ljava/lang/String;
      34: invokevirtual #10                 // Method java/io/PrintStream.println:(Ljava/lang/String;)V
      37: return

  public static int add(int, int);
    Code:
       0: iload_0
       1: iload_1
       2: iadd
       3: ireturn
}

```