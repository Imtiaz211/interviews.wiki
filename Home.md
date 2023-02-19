Welcome to the WikisAll wiki!
## Largest Number from Array
let arraySequence = [984,10,324,45,90,980] \
        var max = arraySequence[0] \
                   for val in 0..<arraySequence.count { \
            if arraySequence[val] > max { \
                max = arraySequence[val] \
            } \
        } \
        print(max)\
