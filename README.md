<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" alt="Ayoub Moussaif, computer science engineering student at UM6P, Morocco. Internship wanted: June to August 2027." width="100%">
</picture>

I like building the parts that usually stay hidden: storage engines, compilers, 3D inspection and ranking models. I'm looking for a **software development or AI/ML internship**.

**[Portfolio](https://msfayoub.github.io/AyoubMOUSSAIF/)** &nbsp;·&nbsp; **[LinkedIn](https://www.linkedin.com/in/ayoub-moussaif-1287a9354/)** &nbsp;·&nbsp; **[Email](mailto:Ayoub.MOUSSAIF@um6p.ma)**

## Projects

<table>
<tr>
<td colspan="2" valign="top">

### [scan-to-cad](https://github.com/msfayoub/scan-to-cad)
Compares a 3D scan of a part with its CAD model and tells real defects from scanner noise. **[Try it in your browser](https://msfayoub.github.io/scan-to-cad/):** dent the part and see if it is found.

<a href="https://msfayoub.github.io/scan-to-cad/"><img src="https://raw.githubusercontent.com/msfayoub/scan-to-cad/main/docs/demo.gif" alt="The inspector finds a 0.128 mm dent and misses a 0.029 mm dent" width="100%"></a>

**0.08 mm:** depth at which it finds 90% of 12 mm wide dents, from 1,800 simulated tests

`C++17` `3D geometry` `statistics` `WebAssembly`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [lsmkv](https://github.com/msfayoub/lsmkv)
Two crash-safe storage engines behind one interface: an LSM tree and a B+ tree with ARIES recovery.

**80,000+** simulated power losses, no synced write lost

`C++17` `databases` `concurrency`

</td>
<td width="50%" valign="top">

### [movie-recommender](https://github.com/msfayoub/movie-recommender)
Suggests movies and says which of your favorites each suggestion is based on. Trained on 20 million ratings.

**2.3x** the ranking quality (NDCG@10) of a popularity list

`Python` `machine learning` `FastAPI`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [Reverse-Proxy](https://github.com/msfayoub/Reverse-Proxy)
Load balancer with health checks and an admin API. Uses only the Go standard library.

**Automatic failover:** refused requests go to another server

`Go` `networking` `concurrency`

</td>
<td width="50%" valign="top">

### [MAY_Compiler](https://github.com/msfayoub/MAY_Compiler)
Compiles a small typed language to RISC-V assembly. Team course project; I contributed nested functions.

**Tested end to end:** compiled samples run in a RISC-V simulator

`C` `Flex` `Bison`

</td>
</tr>
</table>

<sub>I built scan-to-cad, lsmkv and movie-recommender with AI assistance, and used it to rework and test Reverse-Proxy.</sub>

## Experience

**Software Development Intern, Groupe Managem** · June to July 2026<br>
Built an offline Kotlin Android app that replaced Excel-based tracking of warehouse equipment.

**3D Model Processing Intern, Stellantis** · February to June 2026<br>
Processed 3D meshes in Python to compare scanned parts with their CAD models.

## Competitions

| Result | Competition | Year |
|---|---|---|
| **2nd overall**, best attack model | CYBER.AI, UM6P | 2026 |
| **Bronze medal** | Game of Codes | 2026 |
| **12th nationally**, team | Moroccan Collegiate Programming Contest | 2025 |

## Also in my toolbox

**Web and mobile:** Django, Vue.js, Nuxt.js, Firebase, Android<br>
**DevOps:** Linux, Docker, Jenkins, GitHub Actions, SonarQube<br>
**AI/ML:** computer vision, YOLO, 3D point clouds, recommender systems, RAG<br>
**Spoken languages:** Arabic (native), English (C1), French (B2)
