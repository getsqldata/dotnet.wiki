# Conditionaly add to list

Only add something if istrue, do nothing otherwise:

`List<string> myList = new List<string>();`
`bool istrue = false;`

`if (istrue)`
`{`
    `myList.Add("something");`
`}`

In one line:

`if (istrue) myList.Add("something");`
***
How about this

`public static void AddIf<T>(this List<T> list, bool flag, T obj)`
`{`
    `if (flag) { list.Add(obj); }`
`}`

just pass in flag and item

`myList.AddIf(true, item);`
`myList.AddIf(item!=item2, item2);`
***

