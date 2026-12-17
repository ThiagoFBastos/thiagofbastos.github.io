---
layout: post
title: Resolvendo um problema de Digit DP
subtitle: Um problema de contagem da etapa latino-americana da ICPC de 2013
tags: [algorithms, math, combinatorics, number theory, dynamic programming, c++]
author: Thiago Bastos
mathjax: true
---

Quero falar de um problema muito interessante que apareceu na etapa latino-americana da ICPC de 2013: o [Onze](https://resources.beecrowd.com/repository/UOJ_1494.html), que está disponível no Beecrowd.

Resumidamente, dado um inteiro positivo $n$ não maior que $10^{100}$, queremos saber quantos inteiros são anagramas de $n$ (sem zeros à esquerda) e divisíveis por 11. Como a resposta pode ser enorme, ela deve ser dada módulo $10^{9} + 7$.

À primeira vista parece complicado, mas, se observarmos as propriedades dos números divisíveis por 11, conseguiremos encontrar uma solução.

### A propriedade dos múltiplos de 11

A propriedade de que falo é bem simples: indexando os dígitos a partir de 0 pela direita, $n$ é divisível por 11 se e somente se a diferença entre a soma dos dígitos nas posições pares e a soma dos dígitos nas posições ímpares for divisível por 11.

A prova também é simples. Como $10 \equiv -1 \pmod{11}$, temos $10^{k} \equiv (-1)^{k} \pmod{11}$. Logo, se $a_k$ é o dígito na posição $k$:

$$n = \sum_{k} a_k \cdot 10^{k} \equiv \sum_{k} (-1)^{k} a_k \pmod{11}$$

Ou seja, somamos os dígitos das posições pares com sinal $+1$ e os das posições ímpares com sinal $-1$, e $n$ é múltiplo de 11 exatamente quando esse valor é múltiplo de 11.

### E o que isso tem a ver com Digit DP?

Digit DP é apenas programação dinâmica aplicada aos dígitos de um número. Aqui, vamos usar programação dinâmica sobre os dígitos do número dado e a propriedade acima.

Repare que, para formar um anagrama, só importa decidir, para cada dígito $d$, quantas de suas ocorrências vão para posições pares e quantas vão para posições ímpares, e quais posições serão essas. Como ocorrências do mesmo dígito são indistinguíveis, escolher as posições é uma combinação simples, e assim contamos cada anagrama distinto exatamente uma vez.

A ideia é definir a função $dp(d, par, impar, r)$, que retorna a quantidade de formas de chegar a uma configuração em que:

- $d$ é o último dígito já distribuído (os dígitos $0, 1, \dots, d$ já foram colocados);
- $par$ é a quantidade de posições pares ainda livres;
- $impar$ é a quantidade de posições ímpares ainda livres;
- $r$ é a soma alternada dos dígitos já colocados, módulo 11.

Queremos saber $dp(9, 0, 0, 0)$: todos os dígitos distribuídos, nenhuma posição livre e soma alternada divisível por 11.

### A recorrência

Seja $freq_d$ a frequência do dígito $d$ em $n$ e $\lvert n \rvert$ a quantidade de dígitos de $n$. Com a indexação a partir de 0, há $\lceil \lvert n \rvert / 2 \rceil$ posições pares e $\lfloor \lvert n \rvert / 2 \rfloor$ posições ímpares. O caso base é o estado antes de distribuir qualquer dígito:

$$dp\left(-1, \left\lceil \tfrac{\lvert n \rvert}{2} \right\rceil, \left\lfloor \tfrac{\lvert n \rvert}{2} \right\rfloor, 0\right) = 1$$

Para cada dígito $d$, fixamos quantas ocorrências vão para posições pares ($i$) e quantas vão para posições ímpares ($j$), com $i + j = freq_d$. Cada ocorrência em posição par soma $d$ ao resto e cada uma em posição ímpar subtrai $d$, então:

$$dp(d, par, impar, r) = \sum_{i + j = freq_d} dp\big(d - 1,\ par + i,\ impar + j,\ (r - (i - j) \cdot d) \bmod 11\big) \cdot \binom{par + i}{i} \cdot \binom{impar + j}{j}$$

Os estados com $par > \lceil \lvert n \rvert / 2 \rceil$ ou $impar > \lfloor \lvert n \rvert / 2 \rfloor$ valem 0, e todas as contas são feitas módulo $10^{9} + 7$.

### Zeros à esquerda

Só um momento... ainda não descartamos os anagramas com 0 na frente, que não são números válidos.

Um anagrama inválido tem um 0 na posição mais à esquerda (índice $\lvert n \rvert - 1$). Esse 0 não contribui para a soma alternada, e os dígitos restantes ocupam exatamente as posições $0, 1, \dots, \lvert n \rvert - 2$, com as mesmas paridades. Portanto, cada anagrama inválido divisível por 11 corresponde a exatamente um anagrama divisível por 11 de $n$ sem um de seus zeros, com ou sem zero à frente.

Assim, basta remover um zero qualquer de $n$, calcular a mesma DP para esse novo número e subtrair o resultado da resposta. O que sobra é a quantidade de anagramas de $n$ que são múltiplos de 11 e não têm zeros à esquerda.

### Otimizando

Podemos diminuir o número de componentes da função para ter menos estados. Para isso, omitimos a componente das posições ímpares livres: como sabemos quantos dígitos ainda faltam distribuir ($total$) e quantos deles vão para posições pares ($par$), as posições ímpares livres são $total - par$.

Além disso, na versão iterativa, podemos economizar memória ao não alocar uma matriz para os 10 dígitos, e sim apenas duas camadas, já que cada dígito só depende do anterior.

### Complexidade

Para cada dígito, temos $11 \cdot \lceil \lvert n \rvert / 2 \rceil$ estados e $freq_d + 1$ transições por estado. No total:

$$\sum_{d = 0}^{9} 11 \cdot \left\lceil \tfrac{\lvert n \rvert}{2} \right\rceil \cdot (freq_d + 1) = O(\lvert n \rvert^{2})$$

já que $\sum_d freq_d = \lvert n \rvert$. O pré-cálculo dos binomiais também custa $O(\lvert n \rvert^{2})$.

### Código em C++

```c++
#include "bits/stdc++.h"

using namespace std;

#define INF 1000000000
#define INFLL 1000000000000000000ll
#define EPS 1e-9
#define all(x) x.begin(),x.end()
#define rall(x) x.rbegin(),x.rend()
#define pb push_back
#define fi first
#define sc second

using i64 = long long;
using u64 = unsigned long long;
using ld = long double;
using ii = pair<int, int>;
using i128 = __int128;

i64 exp(i64 n, int p, int m) {
    i64 ans = 1;
    n %= m;
    for(; p > 0; p >>= 1) {
        if(p & 1) ans = ans * n % m;
        n = n * n % m;
    }
    return ans;
}

template<int m>
struct modInt {
    int val;
    
    modInt() {val = 0;}
    modInt(int val) : val {val} {}
    
    modInt operator^(i64 p) {
        return {int(exp(val, p, m))};
    }
    
    modInt& operator^=(int p) {
        val = exp(val, p, m);
        return *this;
    }

    modInt operator+(modInt x) {
        int ans = val + x.val;
        if(ans >= m) ans -= m;
        return {ans};
    }
    
    modInt operator-(modInt x) {
        int ans = val - x.val;
        if(ans < 0) ans += m;
        return {ans};
    }
    
    modInt& operator+=(modInt x) {
        val += x.val;
        if(val >= m) val -= m;
        return *this;
    }
    
    modInt& operator-=(modInt x) {
        val -= x.val;
        if(val < 0) val += m;
        return *this;
    }
    
    modInt operator*(modInt x) {
        return {int(((i64)val * x.val % m + m) % m)};
    }

    modInt& operator*=(modInt x) {
        val = ((i64)val * x.val % m + m) % m;
        return *this;
    }
    
    modInt operator/(modInt x) {
        return {int((val * exp(x.val, m - 2, m) % m + m) % m)};
    }
    
    modInt& operator/=(modInt x) {
        val = (val * exp(x.val, m - 2, m) % m + m) % m;
        return *this;
    }
    
    modInt operator+(i64 x) {
        x = (x % m + m) % m;
        int ans = val + x;
        if(ans >= m) ans -= m;
        return {ans};
    }
    
    modInt operator-(i64 x) {
        x = (x % m + m) % m;
        int ans = val - x;
        if(ans < 0) ans += m;
        return {ans};
    }
    
    modInt& operator+=(i64 x) {
        x = (x % m + m) % m;
        val += x;
        if(val >= m) val -= m;
        return *this;
    }
    
    modInt& operator-=(i64 x) {
        x = (x % m + m) % m;
        val -= x;
        if(val < 0) val += m;
        return *this;
    }
    
    modInt operator*(i64 x) {
        x = (x % m + m) % m;
        return {int((i64)val * x % m)};
    }
    
    modInt& operator*=(i64 x) {
        x = (x % m + m) % m;
        val = (i64)val * x % m;
        return *this;
    }
    
    modInt operator/(i64 x) {
        return {int(val * exp(x, m - 2, m) % m)};
    }
    
    modInt& operator/=(i64 x) {
        val = val * exp(x, m - 2, m) % m;
        return *this;
    }

    bool operator==(modInt other) {
        return val == other.val;
    }

    bool operator!=(modInt other) {
        return val != other.val;
    }
};

template<int m>
ostream& operator<<(ostream& os, modInt<m> v) {
    os << v.val;
    return os;
}

template<int m>
istream& operator>>(istream& is, modInt<m>& v) {
    is >> v.val;
    return is;
}

const int N = 110, K = 11, MOD = 1e9 + 7;

using modint = modInt<MOD>;

modint dp[2][N][K], nck[N][N];

modint countAnagrams(string& s) {
    int n = s.size();
    int frq[10] = {0};

    for(char c : s) ++frq[c - '0'];

    const int mid = (n + 1) / 2;

    for(int i = 0; i <= mid; ++i)
        for(int m = 0; m < 11; ++m)
            dp[0][i][m] = 0;


    dp[0][mid][0] = 1;

    int total = n;

    for(int d = 0; d <= 9; ++d) {
        if(!frq[d]) continue;

        for(int i = 0; i <= mid; ++i) {
            for(int m = 0; m < 11; ++m) {
                dp[1][i][m] = dp[0][i][m];
                dp[0][i][m] = 0;
            }
        }

        for(int i = 0; i <= mid; ++i) {
            for(int m = 0; m < 11; ++m) {
                for(int ev = 0; ev <= frq[d]; ++ev) {
                    int od = frq[d] - ev;
                    int ad = (ev - od + 1111) * d;
                    if(i < ev || total - i < od) continue;
                    dp[0][i - ev][(m + ad) % 11] += nck[i][ev] * nck[total - i][od] * dp[1][i][m];
                }
            }
        }

        total -= frq[d];
    }

    return dp[0][0][0];
}

void solve() {
    string s;

    while(cin >> s) {

        for(int i = 0; i <= (int)s.size(); ++i) {
            nck[i][0] = nck[i][i] = 1;
            for(int j = 1; j < i; ++j)
                nck[i][j] = nck[i - 1][j] + nck[i - 1][j - 1];
        }

        modint ans = countAnagrams(s);
        
        size_t pos = s.find('0');
        
        if(pos != string :: npos) {
            s.erase(pos, 1);
            ans -= countAnagrams(s);
        }

        cout << ans << '\n';
    }
}

int main() {
    ios_base :: sync_with_stdio(false);
    cin.tie(0);
    int t = 1;
    //cin >> t;
    while(t--) solve();
    return 0;
}
```