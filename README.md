# A frequency bound above 0.4042 for union-closed families

**Puniru** · 13 December 2026

[English proof (PDF)](note.pdf) · [Verification files (ZIP)](https://github.com/Puniru01/frankl-4042/raw/refs/heads/main/certificate.zip)

For every finite union-closed family $\mathcal F$ containing a nonempty set, we prove

$$
\max_{x\in\bigcup\mathcal F}\frac{|\{A\in\mathcal F:x\in A\}|}{|\mathcal F|}
\ \ge\ \frac{2807169}{6944990}\ >\ 0.404200582002.
$$

This gives the same universal lower bound for Frankl’s union-closed sets conjecture. The conjectured value is $1/2$. The computer-assisted proof combines conditional resampling, shifts and estimates for coordinates of low entropy.

## 中文说明

对任意包含非空集合的有限并闭族，都存在一个元素，使得含有它的成员占全族的比例至少为 **2807169/6944990**，因而严格大于 **0.404200582002**。Frankl 猜想给出的目标是 **1/2**。

[英文论文](note.pdf) 介绍前人结果并给出完整证明。证明结合了条件重抽样、移位和低熵坐标估计。[验证附件](https://github.com/Puniru01/frankl-4042/raw/refs/heads/main/certificate.zip) 包含本证明所用的程序和证书数据。

## Verification / 复核

Extract the ZIP and run the following commands. Section 10 of the note describes the checks and data formats.

解压附件后运行以下命令。论文第 10 节说明了检验步骤与数据格式。

```sh
cd certificate
python3 -B -S verify.py
```

Use Python 3.10+ with assertions enabled and a C++17 compiler supporting `__int128` and UBSan. The temporary directory must allow execution. The checks are computationally intensive. The note reports the original computation. The packaged verifier has not been rerun for this release.

需要启用断言的 Python 3.10 或更高版本、支持 `__int128` 和 UBSan 的 C++17 编译器，以及允许执行程序的临时目录。完整复核计算量较大。论文引用原有计算记录，本次发布未重新运行整理后的验证程序。
