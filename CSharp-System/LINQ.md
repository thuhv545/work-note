| Method                          | Does                       | Example                                  |
| ------------------------------- | -------------------------- | ---------------------------------------- |
| `Where`                         | filter                     | `nums.Where(n => n > 2)`                 |
| `Select`                        | transform                  | `people.Select(p => p.Name)`             |
| `ToList` / `ToArray`            | run the query and store it | `query.ToList()`                         |
| `FirstOrDefault`                | first match, or default    | `people.FirstOrDefault(p => p.Age > 20)` |
| `Any`                           | does any match?            | `nums.Any(n => n < 0)`                   |
| `OrderBy` / `OrderByDescending` | sort                       | `people.OrderBy(p => p.Age)`             |
| `Count` / `Sum` / `Max` / `Min` | aggregate                  | `people.Max(p => p.Age)`                 |
| `GroupBy`                       | group by a key             | `people.GroupBy(p => p.Age)`             |
| `ToDictionary`                  | build a lookup             | `people.ToDictionary(p => p.Name)`       |
| `Distinct`                      | remove duplicates          | `nums.Distinct()`                        |

P/S: ThenBy() tiêu chí cho các item bằng nhau

    var result = people
        .OrderBy(p => p.Age)      // 25, 30, 30
        .ThenBy(p => p.Name);     // among the 30s: An before Chi
