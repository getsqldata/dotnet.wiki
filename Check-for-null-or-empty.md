 `if ( (myList!= null) && (!myList.Any()) )`
 `{`
     `// Add new item`
     `myList.Add("new item"); `
 `}`


***
`public static class IEnumerableExtension`
`{       `
    `public static IEnumerable<T> Safe<T>(this IEnumerable<T> source)`
    `{`
        `if (source == null)`
        `{`
            `yield break;`
        `}`

        `foreach (var item in source)`
        `{`
            `yield return item;`
        `}`
    `}`
`}`
And then, you can do the same like:

` if (!myList.Safe().Any())`
 `{`
      `// Add new item`
      `myList.Add("new item"); `
 `}`

***
`if (!(myList?.Any() ?? false))`
`{`
    `// Add new item`
    `myList.Add("new item"); `
`}`

***
`if (list?.Any() != true)`
`{`
    `// Handle null or empty list`
`}`

***
`if(myList != null && myList.Count == 0){`
  `// The list is empty. Add something here`
`}`