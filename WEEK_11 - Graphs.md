# Графи — материали по СДА (C++)

## 1. Какво е граф?

**Граф** е съвкупност от **върхове** (обектите) и **ребра** (връзките между тях).

Записва се така: $G = (V, E)$, където $V$ е множеството от върхове, а $E$ е множеството от ребра.


### Примерен граф:

![Примерен граф](images/graph-intro.svg)

- `V = {0, 1, 2, 3, 4, 5}`
- `E = {(0,1), (0,2), (1,2), (1,3), (2,5), (3,4), (3,5)}`

---

## 2. Основни термини

### Път

Последователност от ребра, която свързват върхове в граф.

### Цикъл

Път в граф с дължина повече от 2, при който първият и последният връх съвпадат.

### Степен

Броят на връзките (ребрата) на даден връх.

При насочен граф се разграничават:
- **Входяща степен (In-degree)** – броят на ребрата, които влизат във върха.
- **Изходяща степен (Out-degree)** – броят на ребрата, които излизат от върха.

### Свързаност

Графът е **свързан**, ако от всеки връх може да се достигне до всеки друг връх.

### Цикличност

Граф, който не съдържа цикли, се нарича **ацикличен**.

---

## 3. Видове графи

| Вид | Определение |
|---|---|
| **Ненасочен** | Ребрата нямат посока: `(0,1)` е същото като `(1,0)`. |
| **Насочен** | Ребрата имат посока: `(0,1)` е различно от `(1,0)`. |
| **Претеглен** | На всяко ребро е зададено тегло (време, разстояние...). |
| **Непретеглен** | Ребрата нямат тегла (всички се считат за равни) |
| **Sparse** | `\|E\| ≈ \|V\|`. |
| **Dense** | `\|E\| ≈ \|V\|²` |
| **DAG** | Насочен ацикличен граф. |

### Примери:

<table border="0" style="border-collapse: collapse; border: none;">
  <tr>
    <td align="center" style="border: none;"><b>Ненасочен</b><br/><img src="images/graph-undirected.svg" width="300" alt="Ненасочен граф"/></td>
    <td align="center" style="border: none;"><b>Насочен</b><br/><img src="images/graph-directed.svg" width="300" alt="Насочен граф"/></td>
  </tr>
  <tr>
    <td align="center" style="border: none;"><b>Претеглен</b><br/><img src="images/graph-weighted.svg" width="300" alt="Претеглен граф"/></td>
    <td align="center" style="border: none;"><b>Непретеглен</b><br/><img src="images/graph-unweighted.svg" width="300" alt="Непретеглен граф"/></td>
  </tr>
</table>

---

## 4. Сравнение: графи и дървета

| Критерий | Граф | Дърво |
|---|---|---|
| Определение | `G = (V, E)`: върхове и ребра между тях | Свързан граф без цикли |
| Цикли | Може да има | Няма |
| Свързаност | Може да е несвързан | Винаги е свързан |

**Връзка:**
- Всяко дърво е граф, но не всеки граф е дърво.
- Дървото е минимално свързан граф: ако махнеш ребро, става несвързан; ако добавиш ребро, се образува цикъл.

### Пример:

<table border="0" style="border-collapse: collapse; border: none;">
  <tr>
    <td align="center" style="border: none;"><b>Дърво</b><br/><img src="images/graph-tree.svg" width="300" alt="Дърво"/></td>
    <td align="center" style="border: none;"><b>Граф</b><br/><img src="images/graph-not-tree.svg" width="300" alt="Граф с цикъл"/></td>
  </tr>
</table>

---

## 5. Представяне на графи в C++

Нека разгледаме следния **насочен** граф с `n = 6` върха (индексиране от `0`):

![Насочен граф — пример за представяне](images/graph-directed-main.svg)

### 5.1. Матрица на съседството

Квадратна матрица `n x n`, в която `adj[u][v] = 1`, ако има ребро **от `u` до `v`**, и `0` в противния случай.

Матрицата е **симетрична** при **ненасочен граф**: реброто `u—v` е същото като `v—u`, затова `adj[u][v] = 1` ⇔ `adj[v][u] = 1` и матрицата е огледална спрямо главния диагонал.

```
      0 1 2 3 4 5
  0 [ 0 1 0 1 0 0 ]
  1 [ 0 0 1 1 1 0 ]
  2 [ 0 0 0 0 0 1 ]
  3 [ 0 0 0 0 0 0 ]
  4 [ 0 0 0 0 0 1 ]
  5 [ 0 0 0 0 0 0 ]
```

### 5.2. Списък на съседите

Всеки връх има списък (вектор) с върховете, до които има **изходящо** ребро (при ненасочен граф — **всички съседи**).

```
0: 1 3
1: 2 3 4
2: 5
3: 
4: 5
5: 
```

### 5.3. Списък на ребрата

Просто вектор от всички ребра.

```
0 → 1
0 → 3
1 → 3
1 → 2
1 → 4
2 → 5
4 → 5
```

### 5.4. Сравнение между вариантите

| Критерий | Матрица на съседство | Списък на съседите | Списък на ребрата |
|---|---|---|---|
| **Памет** | `O(V²)` | `O(V + E)` | `O(E)` |
| **Проверка дали има ребро `u→v`** | `O(1)` | `O(deg(u))` | `O(E)` |

---

## 6. Обхождане на графи: BFS и DFS
 
### 6.1. BFS — Breadth-First Search
 
**Идея:** обхождаме графа **на нива** — първо стартовия връх, после всички негови съседи, после техните съседи и т.н. Използва **опашка (queue)**.
 
**Алгоритъм:**
1. Слагаме стартовия връх `s` в опашката и го маркираме като посетен.
2. Докато опашката не е празна:
   - вадим първия елемент `u`;
   - за всеки непосетен съсед `v` на `u`: маркираме го като посетен и го слагаме в опашката.
 
```cpp
void bfs(const vector<vector<int>>& graph, int start) {
    int n = graph.size();
    vector<bool> visited(n, false);
    queue<int> q;
 
    q.push(start);
    visited[start] = true;
 
    while (!q.empty()) {
        int u = q.front();
        q.pop();
        cout << u << " ";
 
        for (int v : graph[u]) {
            if (!visited[v]) {
                visited[v] = true;
                q.push(v);
            }
        }
    }
}
```
 
### 6.2. DFS — Depth-First Search
 
**Идея:** слизаме **възможно най-дълбоко** по един път, докато стигнем връх, от който няма къде да продължим (всички съседи са посетени), и тогава се връщаме назад. Използва **стек** — най-естествено чрез **рекурсия**.
 
**Алгоритъм (рекурсивен)** — `DFS(u)`:
1. Маркираме `u` като посетен и го обработваме.
2. За всеки съсед `v` на `u`:
   - ако `v` не е посетен: извикваме `DFS(v)` (рекурсията е неявният стек).
 
**Код:**
 
```cpp
void dfs(const vector<vector<int>>& graph, vector<bool>& visited, int u) {
    visited[u] = true;
    cout << u << " ";
 
    for (int v : graph[u])
        if (!visited[v])
            dfs(graph, visited, v);
}
```
 
#### Итеративен вариант
 
Рекурсията ползва програмния стек, който е с ограничен размер. При много голям граф рекурсията може да стане твърде дълбока и стекът може да се препълни (stack overflow). Затова вместо рекурсия може да се използва собствен, явен стек (`stack<int>`).
 
### 6.3. Сравнение BFS vs DFS
 
| | BFS | DFS |
|---|---|---|
| Структура | Опашка | Стек / рекурсия |
| Ред на обхождане | На нива („в ширина“) | „В дълбочина“ |
| Най-кратък път (в непретеглен граф) | **Да** | Не |
 
---

## 7. Свързани компоненти
 
**Свързана компонента** е група върхове, между които можем да стигнем един до друг по ребрата на графа, а до останалите върхове — не можем.
 
### Пример
![Свързани компоненти](images/graph-components.svg)
 
Компоненти: `{0,1,2,5}`, `{3,4,7}`, `{6}`, `{8,9}` → **4 компоненти**.
 
### Вариант 1: с `bool` масив — само броим компонентите
 
**Как се използва `visited`:** `vector<bool> visited(n, false)` казва само „посетен / непосетен“.
 
- **Инициализация:** всички елементи са `false` — никой връх още не е посетен.
- **Проверка:** обхождаме върховете по ред `0 … n-1` и пускаме BFS/DFS само от тези с `visited[i] == false`. Всеки такъв връх е начало на **нова компонента**.
- **Маркиране:** веднага щом влезем във връх `u`, записваме `visited[u] = true` — **преди** да обходим съседите му. Така никога не влизаме два пъти в един и същ връх (иначе при цикъл обхождането би се въртяло безкрайно).
- **Резултат:** всеки връх се посещава **точно веднъж**, затова сложността е `O(V + E)`. Компонентите се броят, но **не знаем кой връх в коя компонента е**.
 
**Алгоритъм:**
1. Започваме с `count = 0`.
2. За всеки връх `i` от `0` до `n-1`:
   - ако `visited[i] == false`: увеличаваме `count` (намерихме нова компонента) и пускаме BFS/DFS от `i`, който маркира всички достижими от `i` върхове.
 
```cpp
void dfs(const vector<vector<int>>& graph, vector<bool>& visited, int u) {
    visited[u] = true;

    for (int v : graph[u])
        if (!visited[v])
            dfs(graph, visited, v);
}
 
int countComponents(const vector<vector<int>>& graph) {
    int n = graph.size();
    vector<bool> visited(n, false);
    int count = 0;

    for (int i = 0; i < n; i++) {
        if (!visited[i]) {
            count++;
            dfs(graph, visited, i);
        }
    }

    return count;
}
```
 
### Вариант 2: с `int` масив — запомняме номера на компонентата
 
**Как се използва `visited`:** пак е `visited`, но от тип `int`. `visited[v]` е номерът на компонентата, в която се намира връх `v`, а стойността `-1` значи „още не е посетен“.
 
- **Инициализация:** `vector<int> visited(n, -1)` — всички върхове са непосетени.
- **Проверка:** `visited[v] == -1` **замества** `!visited[v]`. Пускаме обхождане от всеки `i` с `visited[i] == -1` — той е начало на **нова компонента**.
- **Маркиране:** при влизане във `u` записваме `visited[u] = count`. Това е едновременно „маркирам като посетен“ и „запомням в коя компонента е“.
 
**Алгоритъм:**
1. Започваме с `count = 0` и `visited[v] = -1` за всички върхове.
2. За всеки връх `i` от `0` до `n-1`:
   - ако `visited[i] == -1`: увеличаваме `count` (нова компонента) и пускаме BFS/DFS от `i`, който записва `visited[u] = count` за всички достижими от `i` върхове.
 
```cpp
void dfs(const vector<vector<int>>& graph, vector<int>& visited, int u, int count) {
    visited[u] = count;
    
    for (int v : graph[u])
        if (visited[v] == -1)
            dfs(graph, visited, v, count);
}
 
vector<int> labelComponents(const vector<vector<int>>& graph) {
    int n = graph.size();
    vector<int> visited(n, -1);
    int count = 0;
    
    for (int i = 0; i < n; i++) {
        if (visited[i] == -1) {
            count++;
            dfs(graph, visited, i, count);
        }
    }

    return visited;
}
```
 
Предимства:
- `visited[u] == visited[v]` отговаря мигновено на въпроса „свързани ли са `u` и `v`?“;
- с едно обхождане можем да изведем всички върхове, групирани по компоненти.
 
---

## 8. Цикли в неориентиран и ориентиран граф
 
### 8.1. Цикъл в НЕориентиран граф
 
**Как се използва `visited`:** както при обикновения DFS, но ни трябва и **родител**:
 
- `visited[u] = true` при влизане във `u`;
- за всеки съсед `v` на `u`:
  - `visited[v] == false` → продължаваме с `DFS(v, u)` (`u` е родител на `v`);
  - `visited[v] == true` → питаме: **`v` родителят ли е?** Ако **не** → намерихме цикъл.
 
**Защо проверяваме за родител:** в неориентиран граф реброто `u—v` е записано и в списъка на `u`, и в списъка на `v`. Затова от `v` винаги ще видим родителя му като „посетен“. Без проверката `v != parent` **всеки** граф с поне едно ребро би изглеждал цикличен.
 
**Алгоритъм** — `DFS(u, parent)`:
1. Маркираме `u` като посетен.
2. За всеки съсед `v` на `u`:
   - ако `v` не е посетен: извикваме `DFS(v, u)`;
   - ако `v` е посетен и `v != parent`: **намерихме цикъл**.
 
```cpp
bool hasCycle(const vector<vector<int>>& graph, vector<bool>& visited,
              int u, int parent) {
    visited[u] = true;

    for (int v : graph[u]) {
        if (!visited[v]) {
            if (hasCycle(graph, visited, v, u)) 
                return true;
        } 
        else if (v != parent) {
            return true;
        }
    }

    return false;
}
 
bool hasCycle(const vector<vector<int>>& graph) {
    vector<bool> visited(graph.size(), false);
    
    for (int i = 0; i < (int)graph.size(); i++) {
        if (!visited[i]) {
            if (hasCycle(graph, visited, i, -1)) 
                return true;
        }
    }
    
    return false;
}
```
 
### 8.2. Цикъл в ОРИЕНТИРАН граф
 
Тук само `visited` **не стига**. Ребро към вече посетен връх може да сочи към:
- **напълно завършен** подграф → това **не е** цикъл;
- връх, който **още се обхожда** (лежи в текущата пътека) → това **е** цикъл.
 
`visited` не различава двата случая.
 
**Решение:** `visited` си остава само „посетен или не“, и добавяме `inStack` — `unordered_set` с върховете, които са **в текущата DFS пътека** (влезли сме, но още не сме излезли от рекурсията):
- `visited[v]` — влизали ли сме във `v` някога;
- `v` е в `inStack` — `v` и неговите наследници още се обхождат.
 
**Как се използва `inStack`:**
- при **влизане** в `u`: `visited[u] = true` и добавяме `u` в `inStack`;
- при **излизане** от `u`: махаме `u` от `inStack`;
- за всеки съсед `v`: непосетен → рекурсия; посетен и **в `inStack`** → **ЦИКЪЛ**; посетен и **не е в `inStack`** → завършен връх, игнорираме.
 
**Алгоритъм** — `DFS(u)`:
1. Задаваме `visited[u] = true` и добавяме `u` в `inStack`.
2. За всеки съсед `v` на `u`:
   - ако `v` не е посетен: извикваме `DFS(v)`;
   - ако `v` е посетен и е в `inStack`: **намерихме цикъл**.
3. Махаме `u` от `inStack`.
 
```cpp
bool hasCycle(const vector<vector<int>>& graph, vector<bool>& visited,
              unordered_set<int>& inStack, int u) {
    visited[u] = true;
    inStack.insert(u);

    for (int v : graph[u]) {
        if (!visited[v]) {
            if (hasCycle(graph, visited, inStack, v)) 
                return true;
        } 
        else if (inStack.count(v)) {
            return true;
        }
    }
    
    inStack.erase(u);
    return false;
}
 
bool hasCycle(const vector<vector<int>>& graph) {
    int n = graph.size();
    vector<bool> visited(n, false);
    unordered_set<int> inStack;

    for (int i = 0; i < n; i++) {
        if (!visited[i] && hasCycle(graph, visited, inStack, i))
            return true;
    }

    return false;
}
```

---

## 9. Топологична сортировка
 
### Определение
**Топологична сортировка** е подреждане на върховете на **ориентиран ацикличен граф (DAG)** така, че **за всяко ребро `u → v`, `u` е преди `v`** в подредбата.
 
Съществува **само ако графът няма цикъл**.
 
### Пример
![DAG за топологична сортировка](images/graph-topo.svg)
 
Редиците `0 2 1 4 3 5`, `0 1 3 2 4 5` и `0 2 1 3 4 5` са валидни топологични сортирки, които **могат да се получат с DFS** (един и същ DAG може да има повече от една).
 
### Топологична сортировка с DFS
 
**Основна идея:** правим DFS и **записваме върха в резултата СЛЕД като са обходени всички негови наследници** (при **излизане**, а не при влизане). Накрая **обръщаме** списъка.
 
Върховете без наследници се добавят първи, а стартовите — последни. Затова обърнатият списък дава правилната подредба.
 
**Алгоритъм:**
1. Създаваме `visited[]` (всички `false`) и празен вектор `result`.
2. За всеки връх `u`: ако `u` не е посетен, извикваме `DFS(u)`.
3. Обръщаме `result`.
 
`DFS(u)`:
1. Маркираме `u` като посетен.
2. За всеки съсед `v` на `u`: ако `v` не е посетен, извикваме `DFS(v)`.
3. Добавяме `u` в `result` — **СЛЕД** обхождането на наследниците.
 
Графът е DAG, т.е. **няма цикъл по условие**, затова `visited` е достатъчен. Проверка за цикъл (`inStack`) е нужна само ако не сме сигурни, че входът е DAG.
 
```cpp
void dfs(const vector<vector<int>>& graph, vector<bool>& visited,
         vector<int>& result, int u) {
    visited[u] = true;
    
    for (int v : graph[u])
        if (!visited[v])
            dfs(graph, visited, result, v);
    
    result.push_back(u);
}
 
vector<int> topoSort(const vector<vector<int>>& graph) {
    int n = graph.size();
    vector<bool> visited(n, false);
    vector<int> result;

    for (int i = 0; i < n; i++) {
        if (!visited[i])
            dfs(graph, visited, result, i);
    }

    reverse(result.begin(), result.end());
    return result;
}
```
 
## 10. Задачи за упражнение

### Easy
- [Find the town judge](https://leetcode.com/problems/find-the-town-judge/)
- [Breadth First Search: Shortest Reach](https://www.hackerrank.com/challenges/bfsshortreach/problem)
- [Find if path exists in graph](https://leetcode.com/problems/find-if-path-exists-in-graph/description/)

### Medium
- [Number of provinces](https://leetcode.com/problems/number-of-provinces/description/) (Hackerrank: [Count of areas](https://www.hackerrank.com/contests/sda-2021-2022-test-6-christmas/challenges/challenge-2351))
- [Cyclic graph](https://www.hackerrank.com/contests/sda-homework-10/challenges/-1-12)
- [Course Schedule II](https://leetcode.com/problems/course-schedule-ii)
- [Clone graph](https://leetcode.com/problems/clone-graph/)
- [All paths from Source to Target](https://leetcode.com/problems/all-paths-from-source-to-target/)
- [Премахване на ребра](https://www.hackerrank.com/contests/sda-test5-2022-2023-43wdst52/challenges/challenge-1761/problem)

### Бонус
- [Possible Bipartition - Medium](https://leetcode.com/problems/possible-bipartition/)
- [Find the celebrity - Medium](https://leetcode.com/problems/find-the-celebrity/)

