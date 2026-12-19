# 処理系
- [Clang](#clang)
- [GNU Compiler Collection](#gcc)
- [Intel C++ Compiler](#icc)
- [Microsoft Visual C++](#visual_cpp)

## 本サイトにおける処理系バージョンに記載
本サイトのリファレンスページでは、「処理系」の項目にバージョン番号を記載している。これは、処理系がその機能をサポート開始した厳密なバージョンではなく、リファレンス執筆者が動作確認できたバージョンである。

古くからサポートされている機能だが、古い処理系を入手することが難しい場合などがあるため、本サイトではこのようなルールになっている。


## <a id="clang" href="#clang">Clang</a>
このサイトでは Clang と呼ぶ。「クラン(グ)」と読む。

- ["clang" C Language Family Frontend for LLVM](http://clang.llvm.org/)

### 別名
- clang
- clang++
- Apple LLVMコンパイラ

### C++11の機能を有効にする
- `-std=c++11`オプションを使用する。

### C++14の機能を有効にする
- Clang 3.2から3.4までは、`-std=c++1y`オプションを使用する。
    - GNU拡張を有効にする`-std=gnu++1y`オプションもある。
- Clang 3.5以降は、`-std=c++14`オプションを使用する(以前までのオプションも使用できる)。
    - GNU拡張を有効にする`-std=gnu++14`オプションもある。
- Clang 6.0以降は、C++14がデフォルトとなる。デフォルトバージョンのコンパイルオプションは`-std=gnu++14`

### C++17の機能を有効にする
- Clang 3.5から4.0までは、`-std=c++1z`オプションを使用する。
    - GNU拡張を有効にする`-std=gnu++1z`オプションもある。
- Clang 5.0以降は、`-std=c++17`オプションを使用する(以前までのオプションも使用できる)。
    - GNU拡張を有効にする`-std=gnu++17`オプションもある。
- Clang 16.0以降はC++17がデフォルトとなる。デフォルトバージョンのコンパイルオプションは`-std=gnu++17`

### C++20の機能を有効にする
- Clang 6.0以降は、`-std=c++2a`オプションを使用する。
    - GNU拡張を有効にする`-std=gnu++2a`オプションもある。
- Clang 11.0以降は、`-std=c++20`オプションを使用する(以前までのオプションも使用できる)。
    - GNU拡張を有効にする`-std=gnu++20`オプションもある。

### C++23の機能を有効にする
- Clang 12.0以降は、`-std=c++2b`オプションを使用する。
    - GNU拡張を有効にする`-std=gnu++2b`オプションもある。
- Clang 17.0以降は、`-std=c++23`オプションを使用する(以前までのオプションも使用できる)。
    - GNU拡張を有効にする`-std=gnu++23`オプションもある。

### C++26の機能を有効にする
- Clang 17.0以降は、`-std=c++26`オプションもしくは仮称バージョンの`-std=c++2c`オプションを使用する。
    - GNU拡張を有効にする`-std=gnu++26`および`-std=gnu++2c`オプションもある。

### C++29の機能を有効にする
- Clang 22以降は、`-std=c++2d`オプションを使用する。
    - GNU拡張を有効にする`-std=gnu++2d`オプションもある。


## <a id="gcc" href="#gcc">GNU Compiler Collection</a>
このサイトでは GCC と呼ぶ

- [GCC, the GNU Compiler Collection - GNU Project - Free Software Foundation (FSF)](https://gcc.gnu.org/)
- [Mingw-w64 - GCC for Windows 64 & 32 bits [mingw-w64]](http://mingw-w64.org/)
- [Fortran, C, C++ for Windows](http://www.equation.com/servlet/equation.cmd?fa=fortran) (MinGW バイナリ)

### 別名
- gcc
- g++

### C++11の機能を有効にする
- GCC 4.3から4.6までは、`-std=c++0x`オプションを使用する。
    - GNU拡張を有効にする`-std=gnu++0x`オプションもある。
- GCC 4.7以降は、`-std=c++11`オプションを使用する (旧オプションは非推奨)。
    - GNU拡張を有効にする`-std=gnu++11`オプションもある。


### C++14の機能を有効にする
- GCC 4.8から4.9までは、`-std=c++1y`オプションを使用する。
    - GNU拡張を有効にする`-std=gnu++1y`オプションもある。
- GCC 5.1以降は、`-std=c++14`オプションを使用する (旧オプションは非推奨)。
    - GNU拡張を有効にする`-std=gnu++14`オプションもある。
- GCC 6.1以降は、C++14がデフォルトとなる。デフォルトバージョンのコンパイルオプションは`-std=gnu++14`


### C++17の機能を有効にする
- GCC 6.1以降は、`-std=c++1z`オプションを使用する。
    - GNU拡張を有効にする`-std=gnu++1z`オプションもある。
- GCC 7.1以降は、`-std=c++17`オプションを使用する。
    - GNU拡張を有効にする`-std=gnu++17`オプションもある (旧オプションは非推奨)。
- GCC 11.1以降は、C++17がデフォルトとなる。デフォルトバージョンのコンパイルオプションは`-std=gnu++17`


### C++20の機能を有効にする
- GCC 8.1以降は、`-std=c++2a`オプションを使用する。
    - GNU拡張を有効にする`-std=gnu++2a`オプションもある。
- GCC 10.1以降は、`-std=c++20`オプションを使用する。
    - GNU拡張を有効にする`-std=gnu++20`オプションもある。

### C++23の機能を有効にする
- GCC 11.1以降は、`-std=c++23`オプションもしくは仮称バージョンの`-std=c++2b`オプションを使用する。
    - GNU拡張を有効にする`-std=gnu++23`および`-std=gnu++2b`オプションもある。

### C++26の機能を有効にする
- GCC 14.1以降は、`-std=c++26`オプションもしくは仮称バージョンの`-std=c++2c`オプションを使用する。
    - GNU拡張を有効にする`-std=gnu++26`および`-std=gnu++2c`オプションもある。
- 静的リフレクション機能 (リフレクション演算子`^^`、`<meta>`ヘッダ) は、GCC 16では`-freflection`オプションの指定も必要となる。
    - GCC 17以降は、C++26以降のバージョンを指定した場合に`-freflection`がデフォルトで有効となる。無効にするには`-fno-reflection`オプションを指定する。


## <a id="icc" href="#icc">Intel C++ Compiler</a>
このサイトでは ICC と呼ぶ。

- [XLsoft エクセルソフト : インテル C++ Composer XE Linux 版/インテル C++ コンパイラー XE Linux 版 製品紹介](https://www.xlsoft.com/jp/products/intel/compilers/ccl/index.html?tab=0)
- [XLsoft エクセルソフト : インテル C++ Composer XE Mac OS 版/インテル C++ コンパイラー XE Mac OS 版 製品紹介](https://www.xlsoft.com/jp/products/intel/compilers/ccl/index.html?tab=0)
- [XLsoft エクセルソフト : インテル C++ Composer XE Windows 版/インテル C++ コンパイラー XE Windows 版 製品紹介](https://www.xlsoft.com/jp/products/intel/compilers/ccw/index.html?tab=0)

### 別名
- ICC
- ICL


### C++11の機能を有効にする
- Windowsでは`/Qstd:c++11`、Linux/macOSでは`-std=c++11`オプションを使用する。


### C++14の機能を有効にする
- ICC 16.0からは、Windowsでは`/Qstd:c++14`オプション、Linux/macOSでは`-std=c++14`オプションを使用する。


### C++17の機能を有効にする
- ICC 17.0からは、Windowsでは`/Qstd:c++17`オプション、Linux/macOSでは`-std=c++17`オプションを使用する。


## <a id="visual_cpp" href="#visual_cpp">Microsoft Visual C++</a>
このサイトでは Visual C++ と呼ぶ。Visual Studio 2012 以降、Visual C++は独立した製品名ではなくなり製品Visual Studioのみに含まれるようになったが、当サイトでは製品に含まれているコンポーネント名としてのVisual C++を採用する。

- [Visual Studio - Microsoft Developer Tools](https://www.visualstudio.com/ja-jp/visual-studio-homepage-vs.aspx): Visual C++を含む統合開発環境。
- [Build Tools for Visual Studio](https://visualstudio.microsoft.com/ja/downloads/): コマンドラインのみからコンパイルするために必要な環境を構築するもの。

### 別名
- VC
- VC++
- MSVC
- cl

### <a id="visual_cpp_ver" href="#visual_cpp_ver">バージョンの表記</a>

以下に当サイトにおけるバージョン表記と、製品・バージョン等の対応を示す。

| 表記          | 製品名 [Visual Studio バージョン] <sup><a id="note_ref-t1-1" href="#note-t1-1">†1</a></sup> | VC++ バージョン <sup><a id="note_ref-t1-2" href="#note-t1-2">†2</a></sup> | `_MSC_VER` | `_MSC_FULL_VER` <sup><a id="note_ref-t1-5" href="#note-t1-5">†5</a></sup> |
|---------------|----------------------------------------|-----------------|------------|-----------------|
| 2026 Update 13 | Visual Studio 2026 Version 18.13.2    | 14.52           | 1952       | 195237032       |
| 2026 Update 13 | Visual Studio 2026 Version 18.13.1    | 14.52           | 1952       | 195237032       |
| 2026 Update 13 | Visual Studio 2026 Version 18.13.0    | 14.52           | 1952       | 195237032       |
| 2026 Update 12 | Visual Studio 2026 Version 18.12.2    | 14.52           | 1952       | 195237029       |
| 2026 Update 12 | Visual Studio 2026 Version 18.12.1    | 14.52           | 1952       | 195237029       |
| 2026 Update 12 | Visual Studio 2026 Version 18.12.0    | 14.52           | 1952       | 195237029       |
| 2026 Update 11 | Visual Studio 2026 Version 18.11.4    | 14.51           | 1951       | 195136263       |
| 2026 Update 11 | Visual Studio 2026 Version 18.11.3    | 14.51           | 1951       | 195136260       |
| 2026 Update 11 | Visual Studio 2026 Version 18.11.2    | 14.51           | 1951       | 195136260       |
| 2026 Update 11 | Visual Studio 2026 Version 18.11.1    | 14.51           | 1951       | 195136260       |
| 2026 Update 11 | Visual Studio 2026 Version 18.11.0    | 14.51           | 1951       | 195136260       |
| 2026 Update 10 | Visual Studio 2026 Version 18.10.4    | 14.51           | 1951       | 195136260       |
| 2026 Update 10 | Visual Studio 2026 Version 18.10.3    | 14.51           | 1951       | 195136260       |
| 2026 Update 10 | Visual Studio 2026 Version 18.10.2    | 14.51           | 1951       | 195136260       |
| 2026 Update 10 | Visual Studio 2026 Version 18.10.1    | 14.51           | 1951       | 195136257       |
| 2026 Update 10 | Visual Studio 2026 Version 18.10.0    | 14.51           | 1951       | 195136257       |
| 2026 Update 9  | Visual Studio 2026 Version 18.9.3     | 14.51           | 1951       | 195136257       |
| 2026 Update 9  | Visual Studio 2026 Version 18.9.2     | 14.51           | 1951       | 195136256       |
| 2026 Update 9  | Visual Studio 2026 Version 18.9.1     | 14.51           | 1951       | 195136256       |
| 2026 Update 9  | Visual Studio 2026 Version 18.9.0     | 14.51           | 1951       | 195136256       |
| 2026 Update 8  | Visual Studio 2026 Version 18.8.3     | 14.51           | 1951       | 195136252       |
| 2026 Update 8  | Visual Studio 2026 Version 18.8.2     | 14.51           | 1951       | 195136252       |
| 2026 Update 8  | Visual Studio 2026 Version 18.8.1     | 14.51           | 1951       | 195136252       |
| 2026 Update 8  | Visual Studio 2026 Version 18.8.0     | 14.51           | 1951       | 195136248       |
| 2026 Update 7  | Visual Studio 2026 Version 18.7.4     | 14.51           | 1951       | 195136248       |
| 2026 Update 7  | Visual Studio 2026 Version 18.7.3     | 14.51           | 1951       | 195136248       |
| 2026 Update 7  | Visual Studio 2026 Version 18.7.2     | 14.51           | 1951       | 195136248       |
| 2026 Update 7  | Visual Studio 2026 Version 18.7.1     | 14.51           | 1951       | 195136248       |
| 2026 Update 7  | Visual Studio 2026 Version 18.7.0     | 14.51           | 1951       | 195136247       |
| 2026 Update 6  | Visual Studio 2026 Version 18.6.3     | 14.51           | 1951       | 195136246       |
| 2026 Update 6  | Visual Studio 2026 Version 18.6.2     | 14.51           | 1951       | 195136246       |
| 2026 Update 6  | Visual Studio 2026 Version 18.6.1     | 14.51           | 1951       | 195136244       |
| 2026 Update 6  | Visual Studio 2026 Version 18.6.0     | 14.51           | 1951       | 195136243       |
| 2026 Update 5  | Visual Studio 2026 Version 18.5.3     | 14.50           | 1950       | 195035730       |
| 2026 Update 5  | Visual Studio 2026 Version 18.5.2     | 14.50           | 1950       | 195035730       |
| 2026 Update 5  | Visual Studio 2026 Version 18.5.1     | 14.50           | 1950       | 195035729       |
| 2026 Update 5  | Visual Studio 2026 Version 18.5.0     | 14.50           | 1950       | 195035729       |
| 2026 Update 4  | Visual Studio 2026 Version 18.4.4     | 14.50           | 1950       | 195035728       |
| 2026 Update 4  | Visual Studio 2026 Version 18.4.3     | 14.50           | 1950       | 195035728       |
| 2026 Update 4  | Visual Studio 2026 Version 18.4.2     | 14.50           | 1950       | 195035728       |
| 2026 Update 4  | Visual Studio 2026 Version 18.4.1     | 14.50           | 1950       | 195035727       |
| 2026 Update 4  | Visual Studio 2026 Version 18.4.0     | 14.50           | 1950       | 195035726       |
| 2026 Update 3  | Visual Studio 2026 Version 18.3.3     | 14.50           | 1950       | 195035725       |
| 2026 Update 3  | Visual Studio 2026 Version 18.3.2     | 14.50           | 1950       | 195035725       |
| 2026 Update 3  | Visual Studio 2026 Version 18.3.1     | 14.50           | 1950       | 195035724       |
| 2026 Update 3  | Visual Studio 2026 Version 18.3.0     | 14.50           | 1950       | 195035724       |
| 2026 Update 2  | Visual Studio 2026 Version 18.2.2     | 14.50           | 1950       | 195035724       |
| 2026 Update 2  | Visual Studio 2026 Version 18.2.1     | 14.50           | 1950       | 195035723       |
| 2026 Update 2  | Visual Studio 2026 Version 18.2.0     | 14.50           | 1950       | 195035722       |
| 2026 Update 1  | Visual Studio 2026 Version 18.1.1     | 14.50           | 1950       | 195035721       |
| 2026 Update 1  | Visual Studio 2026 Version 18.1.0     | 14.50           | 1950       | 195035720       |
| 2026           | Visual Studio 2026 Version 18.0.2     | 14.50           | 1950       | 195035719       |
| 2026           | Visual Studio 2026 Version 18.0.1     | 14.50           | 1950       | 195035718       |
| 2026           | Visual Studio 2026 Version 18.0.0     | 14.50           | 1950       | 195035717       |
| 2022 Update 14 | Visual Studio 2022 Version 17.14      | 14.44           | 1944       | 194435219       |
| 2022 Update 14 | Visual Studio 2022 Version 17.14.0    | 14.44           | 1944       | 194435207       |
| 2022 Update 13 | Visual Studio 2022 Version 17.13.2    | 14.43           | 1943       | 194334808       |
| 2022 Update 13 | Visual Studio 2022 Version 17.13.0    | 14.43           | 1943       | 194334808       |
| 2022 Update 12 | Visual Studio 2022 Version 17.12.4    | 14.42           | 1942       | 194234436       |
| 2022 Update 12 | Visual Studio 2022 Version 17.12.3    | 14.42           | 1942       | 194234435       |
| 2022 Update 11 | Visual Studio 2022 Version 17.11.0    | 14.41           | 1941       | 194134120       |
| 2022 Update 10 | Visual Studio 2022 Version 17.10.5    | 14.40           | 1940       | 194033813       |
| 2022 Update 9 | Visual Studio 2022 Version 17.9.2      | 14.39           | 1939       | 193933521       |
| 2022 Update 8 | Visual Studio 2022 Version 17.8.3      | 14.38           | 1938       | 193833133       |
| 2022 Update 7 | Visual Studio 2022 Version 17.7.0      | 14.37           | 1937       | 193732822       |
| 2022 Update 6 | Visual Studio 2022 Version 17.6.2      | 14.36           | 1936       | 193632532       |
| 2022 Update 5 | Visual Studio 2022 Version 17.5.4      | 14.35           | 1935       | 193532217       |
| 2022 Update 4 | Visual Studio 2022 Version 17.4.9      | 14.34           | 1934       | 193431946       |
| 2022 Update 3 | Visual Studio 2022 Version 17.3.6      | 14.33           | 1933       | 193331630       |
| 2022 Update 2 | Visual Studio 2022 Version 17.2.2      | 14.32           | 1932       | 193231329       |
| 2022          | Visual Studio 2022 Version 17.0.2      | 14.30           | 1930       | 193030706       |
| 2022          | Visual Studio 2022 Version 17.0.1      | 14.30           | 1930       | 193030705       |
| 2019 Update 11 | Visual Studio 2019 バージョン 16.11.2  | 14.28           | 1929       | 192930133       |
| 2019 Update 9 | Visual Studio 2019 バージョン 16.9.2   | 14.28           | 1928       | 192829913       |
| 2019 Update 8 | Visual Studio 2019 バージョン 16.8.2   | 14.28           | 1928       | 192829334       |
| 2019 Update 8 | Visual Studio 2019 バージョン 16.8.1   | 14.28           | 1928       | 192829333       |
| 2019 Update 7 | Visual Studio 2019 バージョン 16.7     | 14.27           | 1927       | 192729112       |
| 2019 Update 6 | Visual Studio 2019 バージョン 16.6.2   | 14.26           | 1926       | 192628806       |
| 2019 Update 5 | Visual Studio 2019 バージョン 16.5.1   | 14.25           | 1925       | 192528611       |
| 2019 Update 4 | Visual Studio 2019 バージョン 16.4.0   | 14.24           | 1924       | 192428314       |
| 2019 Update 3 | Visual Studio 2019 バージョン 16.3.2   | 14.23           | 1923       | 192328105       |
| 2019 Update 2 | Visual Studio 2019 バージョン 16.2.3   | 14.22           | 1922       | 192227905       |
| 2019 Update 1 | Visual Studio 2019 バージョン 16.1.2   | 14.21           | 1921       | 192127702       |
| 2019          | Visual Studio 2019 バージョン 16.0.0   | 14.20           | 1920       | 192027508       |
| 2017 Update 9 | Visual Studio 2017 バージョン 15.9.11  | 14.16           | 1916       | 191627030       |
| 2017 Update 9 | Visual Studio 2017 バージョン 15.9.7   | 14.16           | 1916       | 191627027       |
| 2017 Update 9 | Visual Studio 2017 バージョン 15.9.5   | 14.16           | 1916       | 191627026       |
| 2017 Update 9 | Visual Studio 2017 バージョン 15.9.4   | 14.16           | 1916       | 191627025       |
| 2017 Update 9 | Visual Studio 2017 バージョン 15.9.1   | 14.16           | 1916       | 191627023       |
| 2017 Update 9 | Visual Studio 2017 バージョン 15.9.0   | 14.16           | 1916       |                 |
| 2017 Update 8 | Visual Studio 2017 バージョン 15.8.0   | 14.15           | 1915       |                 |
| 2017 Update 7 | Visual Studio 2017 バージョン 15.7.5   | 14.14           | 1914       | 191426433       |
| 2017 Update 7 | Visual Studio 2017 バージョン 15.7.3   | 14.14           | 1914       | 191426430       |
| 2017 Update 7 | Visual Studio 2017 バージョン 15.7.2   | 14.14           | 1914       | 191426429       |
| 2017 Update 7 | Visual Studio 2017 バージョン 15.7.1   | 14.14           | 1914       | 191426428       |
| 2017 Update 6 | Visual Studio 2017 バージョン 15.6.7   | 14.13           | 1913       | 191326132       |
| 2017 Update 6 | Visual Studio 2017 バージョン 15.6.6   | 14.13           | 1913       | 191326131       |
| 2017 Update 6 | Visual Studio 2017 バージョン 15.6.4   | 14.13           | 1913       | 191326129       |
| 2017 Update 6 | Visual Studio 2017 バージョン 15.6.3   | 14.13           | 1913       | 191326129       |
| 2017 Update 6 | Visual Studio 2017 バージョン 15.6.2   | 14.13           | 1913       | 191326128       |
| 2017 Update 6 | Visual Studio 2017 バージョン 15.6.1   | 14.13           | 1913       | 191326128       |
| 2017 Update 6 | Visual Studio 2017 バージョン 15.6.0   | 14.13           | 1913       | 191326128       |
| 2017 Update 5 | Visual Studio 2017 バージョン 15.5.7   | 14.12           | 1912       | 191225835       |
| 2017 Update 5 | Visual Studio 2017 バージョン 15.5.6   | 14.12           | 1912       | 191225835       |
| 2017 Update 5 | Visual Studio 2017 バージョン 15.5.4   | 14.12           | 1912       | 191225834       |
| 2017 Update 5 | Visual Studio 2017 バージョン 15.5.3   | 14.12           | 1912       | 191225834       |
| 2017 Update 5 | Visual Studio 2017 バージョン 15.5.2   | 14.12           | 1912       | 191225831       |
| 2017 Update 4 | Visual Studio 2017 バージョン 15.4.5   | 14.11           | 1911       | 191125547       |
| 2017 Update 4 | Visual Studio 2017 バージョン 15.4.4   | 14.11           | 1911       | 191125542       |
| 2017 Update 3 | Visual Studio 2017 バージョン 15.3.3   | 14.11           | 1911       | 191125507       |
| 2017 Update 2 <sup><a id="note_ref-t1-3-a" href="#note-t1-3">†3</a></sup> | Visual Studio 2017 バージョン 15.2     | 14.10           | 1910       | 191025017       |
| 2017 Update 1 <sup><a id="note_ref-t1-3-b" href="#note-t1-3">†3</a></sup> | Visual Studio 2017 バージョン 15.1     | 14.10           | 1910       | 191025017       |
| 2017          | Visual Studio 2017 バージョン 15.0     | 14.10 <sup><a id="note_ref-t1-4" href="#note-t1-4">†4</a></sup> | 1910       | 191025017       |
| 2015 Update 3 | Visual Studio 2015 Update 3 [14.0]     | 14.0            | 1900       | 190024210       |
| 2015 Update 2 | Visual Studio 2015 Update 2 [14.0]     | 14.0            | 1900       | 190023918       |
| 2015 Update 1 | Visual Studio 2015 Update 1 [14.0]     | 14.0            | 1900       | 190023506       |
| 2015          | Visual Studio 2015          [14.0]     | 14.0            | 1900       | 190023026       |
| 2013 Update 5 | Visual Studio 2013 Update 5 [12.0]     | 12.0            | 1800       | 180040629       |
| 2013 Update 4 | Visual Studio 2013 Update 4 [12.0]     | 12.0            | 1800       | 180031101       |
| 2013 Update 3 | Visual Studio 2013 Update 3 [12.0]     | 12.0            | 1800       | 180030723       |
| 2013 Update 2 | Visual Studio 2013 Update 2 [12.0]     | 12.0            | 1800       | 180030501       |
| 2013 Update 1 <sup><a id="note_ref-t1-3-c" href="#note-t1-3">†3</a></sup> | Visual Studio 2013 Update 1 [12.0]     | 12.0            | 1800       | 180021005       |
| 2013          | Visual Studio 2013          [12.0]     | 12.0            | 1800       | 180021005       |
| 2012 Update 4 | Visual Studio 2012 Update 4 [11.0]     | 11.0            | 1700       | 170061030       |
| 2012 Update 3 | Visual Studio 2012 Update 3 [11.0]     | 11.0            | 1700       | 170060610       |
| 2012 Update 2 | Visual Studio 2012 Update 2 [11.0]     | 11.0            | 1700       | 170060315       |
| 2012 Update 1 | Visual Studio 2012 Update 1 [11.0]     | 11.0            | 1700       | 170051106       |
| 2012          | Visual Studio 2012          [11.0]     | 11.0            | 1700       | 170050727       |
| 2010 SP1      | Visual Studio 2010 SP1      [10.0]<br/>Visual C++ 2010 SP1     [10.0] | 10.0 | 1600 | 160040219 |
| 2010          | Visual Studio 2010          [10.0]<br/>Visual C++ 2010         [10.0] | 10.0 | 1600 | 160030319 |
| 2008 SP1      | Visual Studio 2008 SP1      [9.0] <br/>Visual C++ 2008 SP1     [9.0]  | 9.0  | 1500 | 150030729 |
| 2008          | Visual Studio 2008          [9.0] <br/>Visual C++ 2008         [9.0]  | 9.0  | 1500 | 150021022 |
| 2005 SP1      | Visual Studio 2005 SP1      [8.0] <br/>Visual C++ 2005 SP1     [8.0]  | 8.0  | 1400 | 140050727 |
| 2005          | Visual Studio 2005          [8.0] <br/>Visual C++ 2005         [8.0]  | 8.0  | 1400 | 140050320 |
|               | Windows Server 2003 SP1 DDK (for AMD64)                               |      | 1400 | 140040310 |
| 2003 SP1      | Visual Studio .NET 2003 SP1 [7.1]<br/>Visual C++ .NET 2003 SP1 [7.1]  | 7.1  | 1310 | 13106030  |
|               | Windows Server 2003 SP1 DDK                                           |      | 1310 | 13104035  |
| 2003          | Visual Studio .NET 2003     [7.1]<br/>Visual C++ .NET 2003     [7.1]  | 7.1  | 1310 | 13103077  |
|               | Visual Studio Toolkit 2003  [7.1]                                     | 7.1  | 1310 | 13103052  |
|               | Windows Server 2003 DDK                                               |      | 1310 | 13102179  |
| 2002          | Visual Studio .NET 2002     [7.0]<br/>Visual C++ .NET 2002     [7.0]  | 7.0  | 1300 | 13009466  |
|               | Windows XP SP1 DDK                                                    |      | 1300 | 13009176  |
| 6.0 SP6       | Visual Studio 6.0 SP6<br/>Visual C++ 6.0 SP6 | 6.0       | 1200       | 12008804        |
| 6.0 SP5       | Visual Studio 6.0 SP5<br/>Visual C++ 6.0 SP5 | 6.0       | 1200       | 12008804        |
|               | Visual Studio 97 [5.0]<br/>Visual C++ 5.0 | 5.0          | 1100       |                 |
|               | Visual C++ 4.2                         | 4.2             | 1020       |                 |
|               | Visual C++ 4.1                         | 4.1             | 1010       |                 |
|               | Visual C++ 4.0                         | 4.0             | 1000       |                 |
|               | Visual C++ 2.0                         | 2.0             | 900        |                 |
|               | Visual C++ 1.0                         | 1.0             | 800        |                 |
|               | Microsoft C/C++ 7.0                    |                 | 700        |                 |
|               | Microsoft C 6.0                        |                 | 600        |                 |

1. **<a id="note-t1-1" href="#note_ref-t1-1">^</a>** 製品名の列にはVisual C++コンパイラを含む実際に入手する製品の名称を示す。製品のエディション (Express/Standard/Professional/Enterprise/Community 他) は省略する。
    Visual Studioの製品バージョンは、製品名に現れていないときは `[ ～ ]` 内に記す。
    製品バージョンの番号は、2017以降、C++ツールセットのバージョンなど類似のものが色々あるが、ここではメインメニューの [ヘルプ]-[Microsoft Visual Studio のバージョン情報] から確認できるものを指す。
    バージョン表記として "バージョン \<番号\>" と "Version 番号" が混在しているが、これは編集者の裁量によるもので特に理由はない。
    バージョン \<番号\> の表記はリリースノートに見られる「Visual Studio 2017 バージョン 15.0」などに基づく。
    "Version \<番号\>" の表記はバージョン情報の画面に見られる「Version 17.13.0」という表記に基づく。
2. **<a id="note-t1-2" href="#note_ref-t1-2">^</a>** VC++バージョンの列にはVisual C++ツールセットのバージョンを記述する。この表では特にVisual C++を入れた時に既定で選択されるツールセットのみについて扱う。Visual Studio 2022においては`C:\Program Files\Microsoft Visual Studio\2022\Community\VC\Tools\MSVC`配下のフォルダ名(`14.39.33519`など)で確認できる。
3. <a id="note-t1-3">^</a> <sup>[**a**](#note_ref-t1-3-a)</sup> <sup>[**b**](#note_ref-t1-3-b)</sup> <sup>[**c**](#note_ref-t1-3-c)</sup> IDEのみ修正され、コンパイラ、ヘッダー、ライブラリ等は変更されなかった。
	- [C++17 Features And STL Fixes In VS 2017 15.3 | Visual C++ Team Blog](https://blogs.msdn.microsoft.com/vcblog/2017/08/11/c17-features-and-stl-fixes-in-vs-2017-15-3/) - "*After VS 2017 RTM, the 15.1 and 15.2 updates improved the IDE. The 15.3 update improves both the IDE and the toolset.*"
	- [Description of Visual Studio 2013 Update 1](https://support.microsoft.com/en-us/help/2911573/description-of-visual-studio-2013-update-1)
4. **<a id="note-t1-4" href="#note_ref-t1-4">^</a>** 2017は2015とバイナリ互換が保たれているためメジャーバージョンアップは行われなかった。その結果、製品バージョンとVisual C++バージョンが一致しなくなった。
  [Binary Compatibility and Pain-free Upgrade: Why Moving to Visual Studio 2017 is almost “too easy”](https://blogs.msdn.microsoft.com/vcblog/2017/03/07/binary-compatibility-and-pain-free-upgrade-why-moving-to-visual-studio-2017-is-almost-too-easy/)
5. **<a id="note-t1-5" href="#note_ref-t1-5">^</a>** `_MSC_FULL_VER`の列は、`_MSC_VER`が更新されないままバージョンアップされた例があるために設けている。2019 Update 8 (バージョン 16.8) と2019 Update 9 (バージョン 16.9) は、VC++バージョンも`_MSC_VER`も同じ値であり、`_MSC_FULL_VER`でしか区別できない。
    ただしこの値の調査は手間がかかるため、記載は任意とする。わからない場合は空欄のままでよい。

- 2015以降、Visual Studioの既定のインストールではVisual C++は入らなくなった。Visual StudioのインストーラでVisual C++コンポーネントを選択する必要がある。
  [Visual Studio 2015 の Visual C++](https://docs.microsoft.com/ja-JP/previous-versions/60k1461a(v=vs.140)?redirectedfrom=MSDN) の [警告] を参照。
- 2017 Update 5からside-by-sideがサポートされ、一つの製品内で同時に複数のVisual C++ツールセットを選択できるようになった。
  [Side-by-side minor version MSVC toolsets in Visual Studio 2017 | Visual C++ Team Blog](https://blogs.msdn.microsoft.com/vcblog/2017/11/15/side-by-side-minor-version-msvc-toolsets-in-visual-studio-2017/)
- コンパイラのバージョン情報は、以下のページで確認できる。
  [Microsoft Visual C++ compiler versioning](https://learn.microsoft.com/en-us/cpp/overview/compiler-versions)

### C++11の機能を有効にする

- C++11は常に有効である

### C++14の機能を有効にする

- C++14は常に有効である
- 2015 Update 3から`/std:c++14`オプションが導入されたが既定値でありC++14を無効化する機能は提供されていない。`_MSVC_LANG`マクロの値は`201402`になる

### C++17の機能を有効にする

- 2015 Update 2以前に実装された機能については、互換性の観点から常に有効である
- 2015 Update 3以降に実装された機能については、`/std:c++17`オプションを使用する。`_MSVC_LANG`マクロの値は`201703`になる

### C++20の機能を有効にする

- 2019 Update 11以降は`/std:c++20`オプションを使用する。それ以前は`/std:c++latest`オプションを使用する


### C++23の機能を有効にする

- 2026 Update 12以降は`/std:c++23`オプションを使用する
- 2022 Update 14以降は`/std:c++23preview`オプションを使用する。2026 Update 12以降では`/std:c++23`の別名となり、非推奨となった
- それ以前は`/std:c++latest`オプションを使用する

以下の機能は、C++23のモードを指定しても既定では有効にならないため、個別にオプションを指定する。

- [`<cmath>`](/reference/cmath.md)・[`<cstdlib>`](/reference/cstdlib.md)の`constexpr`対応 (P0533R9) は、2026 Update 12で実装された。有効化には`/Zc:cmath`オプションを使用する。将来のバージョンでは`/std:c++23`が`/Zc:cmath`を含むようになる予定である
- `constexpr`関数の即時関数への昇格 (P2564R3) は、2026 Update 12で実装され、C++23以降のモードでは既定で有効である。C++20のモードで有効化するには`/Zc:immediateEscalation`オプションを使用する

- [Visual Studio 2026 リリースノート](https://learn.microsoft.com/ja-jp/visualstudio/releases/2026/release-notes)
- [MSVC Build Tools version 14.52 release candidate now available - C++ Team Blog](https://devblogs.microsoft.com/cppblog/msvc-build-tools-version-14-52-release-candidate-now-available/)


### 最新バージョンの言語機能を有効にする

- 2015 Update 3以降は`/std:c++latest`オプションを使用する
- [-std (Specify Language Standard Version) | Microsoft Docs](https://docs.microsoft.com/en-us/cpp/build/reference/std-specify-language-standard-version)
- [Predefined Macros | Microsoft Docs](https://docs.microsoft.com/en-us/cpp/preprocessor/predefined-macros)
- [Standards version switches in the compiler](https://blogs.msdn.microsoft.com/vcblog/2016/06/07/standards-version-switches-in-the-compiler/)
