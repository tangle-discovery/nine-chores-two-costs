# efxk.cpp

```cpp
// efxk: exhaustive EFX decision for additive chore instances given by agent types and kinds of chores.
// Independent implementation written from the definition.
//
// Definition used. Agent i has additive cost c_i >= 0. (X_1..X_n) is EFX when for all i, j and every chore e in X_i:
// c_i(X_i minus e) <= c_i(X_j). With r_i(S) = c_i(S) - (least c_i cost of a chore in S), r_i(empty) = 0, this is
// r_i(X_i) <= c_i(X_j) for all j.
//
// Input: one instance per line on stdin:
//   T K ; n_1 .. n_T ; m_1 .. m_K ; row_1 (K costs) ; ... ; row_T (K costs)
// T agent types with n_t agents each (all agents of a type share a cost row), K kinds with m_k identical copies.
// Output per line: "NONE nodes=<visited>" when no allocation is EFX, else "EFX count=<found, capped> | t:v1,v2,..;.."
// Options: --all N  count up to N EFX allocations (default 1: stop at the first); --plain: no pruning at all, every
// count table is built in full and tested against the definition (slow; a control for the pruned search).
//
// Pruned search. Agents are placed in type order; within a type bundles are placed in nondecreasing index order
// (agents of a type are interchangeable). A partial placement is dropped only if two placed agents already violate
// an EFX inequality, or a placed agent's r exceeds (cost of everything left) / (agents left): the cheapest remaining
// bundle costs her at most that average.
#include <cstdio>
#include <cstdlib>
#include <cstring>
#include <sstream>
#include <string>
#include <vector>
#include <iostream>
typedef long long ll;
static int T, K, N;
static std::vector<int> cnt, mult, typ;            // typ[s] = type of the s-th placed agent
static std::vector<std::vector<ll>> row;           // row[t][k]
static std::vector<std::vector<int>> bun;          // bun[j][k]
static std::vector<std::vector<ll>> cost, rest;    // [t][j]
static std::vector<int> radix;
static ll nodes, found, cap = 1;
static std::vector<int> chosen;
static std::string first;

static void record() {
    if (!first.empty()) return;
    std::ostringstream o;
    for (int s = 0; s < N; s++) {
        o << typ[s] << ":";
        for (int k = 0; k < K; k++) o << bun[chosen[s]][k] << (k + 1 < K ? "," : "");
        if (s + 1 < N) o << ";";
    }
    first = o.str();
}

static void place(int s, int leftIdx, std::vector<ll> &rmax, std::vector<ll> &cmin, int low) {
    if (found >= cap) return;
    int t = typ[s];
    bool last = (s == N - 1);
    const std::vector<int> &left = bun[leftIdx];
    int jlo = last ? leftIdx : low, jhi = last ? leftIdx : (int)bun.size() - 1;
    for (int j = jlo; j <= jhi; j++) {
        const std::vector<int> &v = bun[j];
        bool fits = true;
        for (int k = 0; k < K; k++) if (v[k] > left[k]) { fits = false; break; }
        if (!fits) continue;
        if (last && j < low) continue;               // symmetry order inside the last type
        nodes++;
        if (rest[t][j] > cmin[t]) continue;
        bool ok = true;
        for (int u = 0; u < T; u++) if (rmax[u] > cost[u][j]) { ok = false; break; }
        if (!ok) continue;
        chosen[s] = j;
        if (last) { found++; record(); if (found >= cap) return; continue; }
        std::vector<ll> nr(rmax), nc(cmin);
        if (rest[t][j] > nr[t]) nr[t] = rest[t][j];
        for (int u = 0; u < T; u++) if (cost[u][j] < nc[u]) nc[u] = cost[u][j];
        int nl = leftIdx - j;                         // mixed radix: componentwise subtraction has no borrow
        int q = N - 1 - s;
        bool avg = true;
        for (int u = 0; u < T; u++) if (nr[u] * q > cost[u][nl]) { avg = false; break; }
        if (!avg) continue;
        place(s + 1, nl, nr, nc, typ[s + 1] == t ? j : 0);
        if (found >= cap) return;
    }
}

static ll plainCount() {                              // every count table, straight from the definition
    std::vector<int> idx(N, 0);
    ll visited = 0, good = 0;
    int B = bun.size();
    std::vector<int> a(N, 0);
    while (true) {
        std::vector<int> sum(K, 0);
        for (int s = 0; s < N; s++) for (int k = 0; k < K; k++) sum[k] += bun[a[s]][k];
        bool full = true;
        for (int k = 0; k < K; k++) if (sum[k] != mult[k]) { full = false; break; }
        if (full) {
            visited++;
            bool efx = true;
            for (int i = 0; i < N && efx; i++) {
                int t = typ[i];
                for (int j2 = 0; j2 < N; j2++) if (rest[t][a[i]] > cost[t][a[j2]]) { efx = false; break; }
            }
            if (efx) { good++; if (first.empty()) { chosen = a; record(); } }
        }
        int p = 0;
        while (p < N && ++a[p] == B) a[p++] = 0;
        if (p == N) break;
    }
    nodes = visited;
    return good;
}

int main(int argc, char **argv) {
    bool plain = false;
    for (int i = 1; i < argc; i++) {
        if (!strcmp(argv[i], "--all") && i + 1 < argc) cap = atoll(argv[++i]);
        else if (!strcmp(argv[i], "--plain")) plain = true;
    }
    std::string line;
    while (std::getline(std::cin, line)) {
        if (line.empty() || line[0] == '#') { std::cout << line << "\n"; continue; }
        for (char &ch : line) if (ch == ';' || ch == ',') ch = ' ';
        std::istringstream in(line);
        if (!(in >> T >> K)) { std::cout << "BAD\n"; continue; }
        cnt.assign(T, 0); mult.assign(K, 0); row.assign(T, std::vector<ll>(K, 0));
        for (int t = 0; t < T; t++) in >> cnt[t];
        for (int k = 0; k < K; k++) in >> mult[k];
        for (int t = 0; t < T; t++) for (int k = 0; k < K; k++) in >> row[t][k];
        if (!in) { std::cout << "BAD\n"; continue; }
        N = 0; typ.clear();
        for (int t = 0; t < T; t++) { N += cnt[t]; for (int c = 0; c < cnt[t]; c++) typ.push_back(t); }
        radix.assign(K, 1);
        int B = 1;
        for (int k = 0; k < K; k++) { radix[k] = B; B *= mult[k] + 1; }
        bun.assign(B, std::vector<int>(K, 0));
        for (int j = 0; j < B; j++) { int x = j; for (int k = 0; k < K; k++) { bun[j][k] = x % (mult[k] + 1); x /= mult[k] + 1; } }
        cost.assign(T, std::vector<ll>(B, 0)); rest.assign(T, std::vector<ll>(B, 0));
        for (int t = 0; t < T; t++) for (int j = 0; j < B; j++) {
            ll c = 0, mn = -1;
            for (int k = 0; k < K; k++) if (bun[j][k]) { c += bun[j][k] * row[t][k]; if (mn < 0 || row[t][k] < mn) mn = row[t][k]; }
            cost[t][j] = c; rest[t][j] = mn < 0 ? 0 : c - mn;
        }
        nodes = 0; found = 0; first.clear(); chosen.assign(N, 0);
        if (plain) { found = plainCount(); }
        else {
            std::vector<ll> rmax(T, 0), cmin(T, (ll)4e18);
            place(0, B - 1, rmax, cmin, 0);
        }
        if (found == 0) std::cout << "NONE nodes=" << nodes << "\n";
        else std::cout << "EFX count=" << found << " | " << first << "\n";
    }
    return 0;
}
```
