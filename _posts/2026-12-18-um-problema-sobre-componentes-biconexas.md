---
layout: post
title: Cuidando do Próprio Negócio (ICPC WF 2011)
subtitle: Resolvendo um exercício de componentes biconexas
tags: [algorithms, graphs, articulation points, biconnected components, DFS, c++]
author: Thiago Bastos
mathjax: true
---

### Introdução

Estava revisitando alguns problemas que tinha resolvido e acabei encontrando um belo exercício que foi este: [2199 - Cuidando do Próprio Negócio](https://resources.beecrowd.com/repository/UOJ_2199.html) da final mundial da ICPC de 2011.
Me interessei novamente pela solução, já que para resolver usei  de componentes biconexas.
Lembro de já ter usado essa estrutura anteriormente, mas em pouquíssimos exercícios, o que me cativou ainda mais pela solução que tinha dado.

Tudo bem, vamos ao problema.

Resumindo: no problema é dado um grafo não direcionado em que cruzamentos são os vértices e túneis são as arestas e pede para que você diga o menor número de poços que devem ser instalados em cruzamentos em que se em um cruzamento houver um desabamento e por isso ficar bloqueado, a partir de todos os outros cruzamentos é possível escapar através de um poço. Além disso, também pede o número de combinações em que esse número de poços é possível.

Então vamos a solução do problema!

### Solução

Pense: e se houver um desabamento em um cruzamento e decorrente disso não existir um caminho entre dois cruzamentos? ou seja, se removermos o cruzamento o grafo se tornar desconexo. Com isso, imediatamente observamos que deve ter pelo menos um poço em cada componente do grafo resultante.

Daí vem a árvore de componentes biconexas. Já sabemos que precisamos encontrar os pontos de articulação. Uma componente biconexa (bloco) é um subgrafo maximal sem ponto de articulação próprio, mas que pode conter articulações do grafo original. A árvore tem um vértice para cada bloco e um para cada articulação, e cada articulação é ligada aos blocos que a contêm.

Na implementação eu não construo exatamente essa árvore: removo as articulações, agrupo os vértices restantes nas componentes conexas que sobram e ligo cada componente às articulações vizinhas. Esse grafo pode ter ciclos, mas tem as mesmas folhas da árvore: cada folha é um bloco com uma única articulação, sem contar a articulação. Por isso basta contar os graus.

Assim, o número mínimo de poços que devem ser instalados é exatamente igual ao número de folhas dessa árvore se ele não for biconexo, caso contrário, o número de poços são dois.

**Prova**

Se a árvore tem um único vértice, o grafo é biconexo e nenhum desabamento o desconecta. Um poço só não basta, porque ele mesmo pode desabar. Dois poços sempre bastam: pelo menos um sobrevive e o resto continua conectado. São então 2 poços e $\binom{n}{2}$ combinações.

Caso contrário, a árvore tem pelo menos duas folhas, e cada uma é um bloco com uma única articulação $c$. Se $c$ desabar, os outros vértices da folha ficam isolados, então cada folha precisa de um poço fora de $c$. Como essas partes são disjuntas, são necessários pelo menos tantos poços quanto folhas.

Isso também é suficiente. Coloque um poço em cada folha, fora da articulação. Se cair um vértice que não é articulação, o grafo continua conexo e ainda resta algum poço. Se cair uma articulação, nenhum poço é destruído e cada parte que sobra contém uma folha da árvore, logo um poço.

Numa solução ótima há exatamente um poço por folha, e ele pode estar em qualquer vértice da folha exceto a articulação. Por isso o número de combinações é o produto de (tamanho da folha - 1).

### Complexidade

A complexidade é $O(N \log N)$ por causa das ordenações: a compressão de coordenadas e a remoção de arestas duplicadas entre componentes. Dá para chegar a $O(N)$ trocando ambas por hashtable.

```c++
#include <bits/stdc++.h>

using namespace std;

constexpr int N = 5e4 + 5;

vector<int> g[N], articulation_points;
int id[N], biconnected_vertex_count[N], lo[N], t[N];

int n, tms;

void dfs(int u) {
    int cnt = 0;
    bool flag {};

    lo[u] = t[u] = tms++;

    for(int v : g[u]) {
        if(t[v] == -1) {
            ++cnt;
            dfs(v);

            if(!u)
                continue;

            if(lo[v] >= t[u]) flag = true;

            lo[u] = min(lo[u], lo[v]);
        } else 
            lo[u] = min(lo[u], t[v]);
    }

    if(!u && cnt > 1)
        flag = true;

    if(flag)
        articulation_points.push_back(u);
}

void mark_biconnected_subgraphs(int u, int x) {
    id[u] = x;
    ++biconnected_vertex_count[x];

    for(int v : g[u]) {
        if(id[v] != -1)
            continue;
        mark_biconnected_subgraphs(v, x);
    }
}

void solve(int kase) {
    cin >> n;

    if(!n) 
        exit(0);

    vector<int> coords;
    vector<pair<int, int>> e(n);

    int cnt_biconnected_subgraphs {}, wells {};
    long long combinations = 1;

    for(int i = 0; i < n; ++i) {
        int s, t;
        cin >> s >> t;
        e[i] = {s, t};
        coords.push_back(s);
        coords.push_back(t);
    }

    sort(coords.begin(), coords.end());
    coords.resize(unique(coords.begin(), coords.end()) - coords.begin());

    n = static_cast<int>(coords.size());
    tms = 0;

    memset(t, -1, sizeof(int) * n);
    memset(id, -1, sizeof(int) * n);
    memset(biconnected_vertex_count, 0, sizeof(int) * n);
    
    articulation_points.clear();

    for(int i = 0; i < n; ++i)
        g[i].clear();

    for(const auto [s, t] : e) {
        const int u = lower_bound(coords.begin(), coords.end(), s) - coords.begin();
        const int v = lower_bound(coords.begin(), coords.end(), t) - coords.begin();
        g[u].push_back(v);
        g[v].push_back(u);
    }

    dfs(0);

    for(const int v : articulation_points) {
        biconnected_vertex_count[cnt_biconnected_subgraphs] = 1;
        id[v] = cnt_biconnected_subgraphs++;
    }

    for(int v = 0; v < n; ++v) {
        if(id[v] != -1)
            continue;
        mark_biconnected_subgraphs(v, cnt_biconnected_subgraphs);
        ++cnt_biconnected_subgraphs; 
    }

    vector<int> biconnected_deg(cnt_biconnected_subgraphs, 0);
    vector<pair<int, int>> biconnected_edges;

    for(int v = 0; v < n; ++v) {
        for(int u : g[v]) {
            if(id[u] == id[v]) continue;
            biconnected_edges.push_back({min(id[u], id[v]), max(id[u], id[v])});
        }
    }

    sort(biconnected_edges.begin(), biconnected_edges.end());
    biconnected_edges.resize(unique(biconnected_edges.begin(), biconnected_edges.end()) - biconnected_edges.begin());

    for(const auto [u, v] : biconnected_edges)
        ++biconnected_deg[u], ++biconnected_deg[v];

    for(int v = 0; v < cnt_biconnected_subgraphs; ++v) {
        if(biconnected_deg[v] == 1) {
            ++wells;
            combinations *= biconnected_vertex_count[v];
        } else if(biconnected_deg[v] == 0) {
            wells += 2;
            combinations = biconnected_vertex_count[v] * (biconnected_vertex_count[v] - 1LL) / 2;
        }
    }

    cout << "Case " << kase << ": " << wells << ' ' << combinations << '\n';
}

int main() {
    ios_base :: sync_with_stdio(false);
    cin.tie(0);
    for(int t = 1; ; ++t) solve(t);
    return 0;
}
```