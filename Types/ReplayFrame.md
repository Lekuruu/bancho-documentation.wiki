| Size |    Datatype     | Description           |
|:----:|:---------------:|:----------------------|
|  1   | [[ButtonState]] | What keys are pressed |
|  1   |      char       | See explanation below |
|  4   |      float      | MouseX                |
|  4   |      float      | MouseY                |
|  4   |      sInt       | Time                  |

## History

In the original implementation **b282**, the left and right mouse buttons were sent as separate booleans:

| Size | Datatype | Description |
|:----:|:--------:|:------------|
|  1   |   bool   | LeftMouse   |
|  1   |   bool   | RightMouse  |
|  4   |  float   | MouseX      |
|  4   |  float   | MouseY      |
|  4   |   sInt   | Time        |

---

In **b374**, the ButtonState enum was introduced to support keyboard keys (K1, K2, etc). The second byte after the ButtonState was kept for backwards compatibility with older replays:

| Size |    Datatype     | Description             |
|:----:|:---------------:|:------------------------|
|  1   | [[ButtonState]] | What keys are pressed   |
|  1   |      bool       | Legacy RightMouse bool  |
|  4   |      float      | MouseX                  |
|  4   |      float      | MouseY                  |
|  4   |      sInt       | Time                    |

This is why the "char" after the ButtonState was still kept, since it would otherwise break compatibility with older replays.
