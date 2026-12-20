<!-- quirq-wiki-generated repo=project-films dir=llvm/lab -->

# project-films / llvm/lab

Source: [llvm/lab](https://github.com/quirq-ai/project-films/tree/main/llvm/lab) in [project-films](https://github.com/quirq-ai/project-films).

Each heading is a file that lives **directly** in this folder. Nested folders have their own pages.

### after7.txt

Txt file `after7.txt`. define i32 @sum_01(ptr noundef %a, i32 noundef %n) #0 { entry:
%a.addr = alloca ptr, align 8 %n.addr = alloca i32, align 4 %s = alloca i32, align 4 %i =
alloca i32, align 4 store ptr %a, ptr %a.addr, align 8, !tbaa !6 store i32 %n, ptr %n.addr,
align 4, !tbaa !10 call void @llvm.lifetime.start.p0(i64 4, ptr %s) #2 store i32 0, ptr %s,
align 4, !tbaa !10 call void @llvm.lifetime.start.p0(i64 4, ptr %i) #2 store i32 0.

[`llvm/lab/after7.txt`](https://github.com/quirq-ai/project-films/blob/main/llvm/lab/after7.txt) · code · 2056 bytes

### after95.txt

Txt file `after95.txt`. define i32 @sum_23(ptr nocapture noundef readonly %a, i32 noundef
%n) local_unnamed_addr #0 { entry: %cmp4 = icmp sgt i32 %n, 0 br i1 %cmp4, label
%for.body.preheader, label %for.cond.cleanup.

[`llvm/lab/after95.txt`](https://github.com/quirq-ai/project-films/blob/main/llvm/lab/after95.txt) · code · 3886 bytes

### answers.c

C file `answers.c`. Runs every version of sum that existed between two passes on the numbers
1 to 1,000.

[`llvm/lab/answers.c`](https://github.com/quirq-ai/project-films/blob/main/llvm/lab/answers.c) · code · 494 bytes

### before95.txt

Txt file `before95.txt`. define i32 @sum_22(ptr nocapture noundef readonly %a, i32 noundef
%n) local_unnamed_addr #0 { entry: %cmp4 = icmp sgt i32 %n, 0 br i1 %cmp4, label
%for.body.preheader, label %for.cond.cleanup.

[`llvm/lab/before95.txt`](https://github.com/quirq-ai/project-films/blob/main/llvm/lab/before95.txt) · code · 1347 bytes

### decimals.py

One decimal sum, exactly: what the numbers really add up to, and what 32 bits can keep.
Functions: `add`.

[`llvm/lab/decimals.py`](https://github.com/quirq-ai/project-films/blob/main/llvm/lab/decimals.py) · code · 900 bytes

### decimals.txt

Txt file `decimals.txt`. sum 100: 5.1773777008 + 0.0099999998 = 5.1873777006, kept
5.1873779297 first to last: 7.4854784 last to first: 7.4854717.

[`llvm/lab/decimals.txt`](https://github.com/quirq-ai/project-films/blob/main/llvm/lab/decimals.txt) · code · 121 bytes

### order.txt

Txt file `order.txt`. The pass runs of clang -O2 -c sum.c, in order (run.sh step 5, -mllvm
-print-changed). run pass steps in sum afterwards ("." when the run found nothing to
change).

[`llvm/lab/order.txt`](https://github.com/quirq-ai/project-films/blob/main/llvm/lab/order.txt) · code · 2883 bytes

### out.txt

Txt file `out.txt`. Apple clang version 17.0.0 (clang-1700.0.13.5) Target: arm64-apple-
darwin24.4.0 chip: Apple M4 Max, macOS 15.4.1.

[`llvm/lab/out.txt`](https://github.com/quirq-ai/project-films/blob/main/llvm/lab/out.txt) · code · 22424 bytes

### run.sh

The LLVM film's lab: one six-line function, followed through this Mac's own compiler from
its characters to its bytes. Everything the film shows comes out of this one compiler (Apple
clang), never from the articles' listings, which no compiler printed. Shebang
`#!/usr/bin/env bash`. Functions: `say`, `code`, `size_of`, `bytes_of`. Fails fast (`set
-e`).

[`llvm/lab/run.sh`](https://github.com/quirq-ai/project-films/blob/main/llvm/lab/run.sh) · code · 7147 bytes

### sum.c

C file `sum.c`. int sum(int *a, int n) { int s = 0; for (int i = 0; i < n; i++) s += a[i];
return s; }.

[`llvm/lab/sum.c`](https://github.com/quirq-ai/project-films/blob/main/llvm/lab/sum.c) · code · 97 bytes

### time.c

C file `time.c`. Times a few builds of sum on the same 1,000 numbers. Every call waits for
the answer of the.

[`llvm/lab/time.c`](https://github.com/quirq-ai/project-films/blob/main/llvm/lab/time.c) · code · 3263 bytes

### versions.py

Reads what clang printed after every pass and turns each version of sum into a real
function. Functions: `body`, `steps`, `blocks`.

[`llvm/lab/versions.py`](https://github.com/quirq-ai/project-films/blob/main/llvm/lab/versions.py) · code · 5811 bytes

_Generated 2026-12-20 11:20 UTC from `main`._
