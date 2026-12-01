# United States (Michigan): law history in git

<picture>
<source media="(prefers-color-scheme: dark)" srcset="data/effort-dark.svg">
<img alt="Michigan law in this repository: what it holds, changes by the year they took effect, completeness against the official sources, and the correctness of what is held" src="data/effort-light.svg" width="880">
</picture>


Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country's law: this is the law of Michigan, United States, which global-law reads at `united-states/michigan/acts/`.

The law of Michigan as a git history: one file per provision, with `git blame` and `git log` working line by line. It follows the shared design of [lexifina/global-law](https://github.com/lexifina/global-law).

**What is in it now (not complete)**: 204 chapters of the Michigan Compiled Laws, 2372 Acts, 43685 current sections. Each Act is a folder; MCL chapter 1 is the Constitution of 1963. Eleven acts in chapters 1–4 also have earlier snapshots from July 6, 2019 Internet Archive captures of the Legislature's official chapter XML. Each snapshot is dated by the latest effective date stated in its section History notes or repeal headings; the Constitution snapshot is dated December 22, 2018. The current versions remain in the record.

| MCL chapter | Chapter title | Acts | Sections | Text as of | Folders |
| ---: | --- | ---: | ---: | --- | --- |
| 1 | Constitution of Michigan of 1963 | 1 | 281 | 2026-02-01 | `code/mcl-0001-act-constitution-of-michigan-of-1963/` |
| 2 | State | 31 | 73 | 2026-03-22 | `code/mcl-0002-act-1945-0078/` .. `code/mcl-0002-act-2003-0112/` |
| 3 | Federal and interstate relations | 41 | 208 | 2026-03-25 | `code/mcl-0003-act-1964-0282/` .. `code/mcl-0003-act-2018-0621/` |
| 4 | Legislature | 26 | 185 | 2026-01-18 | `code/mcl-0004-act-1963-0046/` .. `code/mcl-0004-act-2001-0116/` |
| 6 | Impeachments | 1 | 16 | 2026-03-21 | `code/mcl-0006-act-1872-0062/` |
| 8 | Statutes | 4 | 47 | 2026-03-20 | `code/mcl-0008-act-r-s-of-1846/` .. `code/mcl-0008-act-1970-0193/` |
| 10 | Governor | 10 | 38 | 2026-02-06 | `code/mcl-0010-act-r-s-of-1846/` .. `code/mcl-0010-act-e-r-o-no-2002-0007/` |
| 11 | Secretary of state | 4 | 9 | 2026-03-30 | `code/mcl-0011-act-r-s-of-1846/` .. `code/mcl-0011-act-1885-0031/` |
| 12 | State treasurer | 21 | 106 | 2026-03-23 | `code/mcl-0012-act-r-s-of-1846/` .. `code/mcl-0012-act-2011-0267/` |
| 13 | Auditor general | 2 | 2 | 2026-01-29 | `code/mcl-0013-act-r-s-of-1846/` .. `code/mcl-0013-act-2003-0001/` |
| 14 | Attorney general | 9 | 83 | 2026-03-21 | `code/mcl-0014-act-r-s-of-1846/` .. `code/mcl-0014-act-1992-0298/` |
| 15 | Public officers and employees | 30 | 199 | 2026-03-21 | `code/mcl-0015-act-1969-0010/` .. `code/mcl-0015-act-2023-0281/` |
| 16 | Executive organization | 11 | 211 | 2026-04-01 | `code/mcl-0016-act-1964-0017/` .. `code/mcl-0016-act-e-r-o-no-2025-0002/` |
| 17 | State administrative board | 8 | 31 | 2026-02-05 | `code/mcl-0017-act-1921-0002/` .. `code/mcl-0017-act-1967-0266/` |
| 18 | Department of management and budget | 37 | 362 | 2026-01-20 | `code/mcl-0018-act-e-r-o-no-1973-0005/` .. `code/mcl-0018-act-2018-0540/` |
| 19 | Board of state auditors | 3 | 10 | 2026-01-12 | `code/mcl-0019-act-2012-0486/` .. `code/mcl-0019-act-1905-0080/` |
| 21 | Budget and state accounts | 14 | 98 | 2026-03-20 | `code/mcl-0021-act-1919-0071/` .. `code/mcl-0021-act-2018-0323/` |
| 24 | Printing and state documents | 6 | 142 | 2026-03-24 | `code/mcl-0024-act-1899-0044/` .. `code/mcl-0024-act-1996-0101/` |
| 26 | Supreme court reports | 5 | 19 | 2026-03-24 | `code/mcl-0026-act-1927-0385/` .. `code/mcl-0026-act-1909-0190/` |
| 28 | Michigan state police | 48 | 363 | 2026-03-23 | `code/mcl-0028-act-1935-0059/` .. `code/mcl-0028-act-2023-0023/` |
| 29 | Fire prevention | 14 | 132 | 2026-01-27 | `code/mcl-0029-act-1941-0207/` .. `code/mcl-0029-act-2024-0098/` |
| 30 | Civilian defense | 4 | 30 | 2026-03-31 | `code/mcl-0030-act-1951-0203/` .. `code/mcl-0030-act-1976-0390/` |
| 31 | Succession to office | 1 | 15 | 2026-10-30 | `code/mcl-0031-act-1959-0202/` |
| 32 | Military establishment | 17 | 324 | 2026-03-30 | `code/mcl-0032-act-1909-0084/` .. `code/mcl-0032-act-1980-0523/` |
| 33 | Naval militia | 1 | 15 | 2026-03-21 | `code/mcl-0033-act-1893-0184/` |
| 35 | Veterans and members of armed forces | 50 | 252 | 2026-01-24 | `code/mcl-0035-act-1945-0077/` .. `code/mcl-0035-act-2024-0197/` |
| 36 | Michigan veterans' facility | 2 | 17 | 2026-02-08 | `code/mcl-0036-act-e-r-o-no-1991-0007/` .. `code/mcl-0036-act-2016-0560/` |
| 37 | Civil rights | 16 | 142 | 2026-03-23 | `code/mcl-0037-act-2023-0242/` .. `code/mcl-0037-act-e-r-o-no-1993-0013/` |
| 38 | Civil service and retirement | 39 | 860 | 2026-03-20 | `code/mcl-0038-act-1943-0240/` .. `code/mcl-0038-act-2017-0202/` |
| 41 | Townships | 9 | 250 | 2025-05-06 | `code/mcl-0041-act-r-s-of-1846/` .. `code/mcl-0041-act-1951-0033/` |
| 42 | Charter townships | 1 | 46 | 2026-03-20 | `code/mcl-0042-act-1947-0359/` |
| 43 | Fences and fence viewers | 1 | 9 | 2026-03-23 | `code/mcl-0043-act-1978-0034/` |
| 45 | Counties | 18 | 173 | 2026-02-08 | `code/mcl-0045-act-r-s-of-1846/` .. `code/mcl-0045-act-1998-0518/` |
| 46 | County boards of commissioners | 20 | 155 | 2026-02-01 | `code/mcl-0046-act-1851-0156/` .. `code/mcl-0046-act-1966-0261/` |
| 47 | County auditors | 3 | 20 | 2026-03-23 | `code/mcl-0047-act-1913-0275/` .. `code/mcl-0047-act-r-s-of-1846/` |
| 48 | County treasurers | 3 | 17 | 2026-01-26 | `code/mcl-0048-act-r-s-of-1846/` .. `code/mcl-0048-act-1919-0090/` |
| 49 | Prosecuting attorneys | 9 | 37 | 2026-01-16 | `code/mcl-0049-act-1887-0072/` .. `code/mcl-0049-act-r-s-of-1846/` |
| 50 | County clerks | 3 | 11 | 2026-03-23 | `code/mcl-0050-act-r-s-of-1846/` .. `code/mcl-0050-act-1921-0018/` |
| 51 | Sheriffs | 8 | 52 | 2026-03-26 | `code/mcl-0051-act-r-s-of-1846/` .. `code/mcl-0051-act-1966-0298/` |
| 52 | Coroners | 4 | 40 | 2026-03-26 | `code/mcl-0052-act-r-s-of-1846/` .. `code/mcl-0052-act-1953-0181/` |
| 53 | Register of deeds | 3 | 17 | 2026-03-20 | `code/mcl-0053-act-r-s-of-1846/` .. `code/mcl-0053-act-1921-0378/` |
| 54 | Surveyors | 9 | 79 | 2026-01-22 | `code/mcl-0054-act-r-s-of-1846/` .. `code/mcl-0054-act-2022-0081/` |
| 55 | Notaries public | 2 | 38 | 2026-01-25 | `code/mcl-0055-act-r-s-of-1846/` .. `code/mcl-0055-act-2003-0238/` |
| 61 | Villages | 1 | 247 | 2026-03-30 | `code/mcl-0061-act-1895-0003/` |
| 78 | Villages | 1 | 41 | 2026-03-20 | `code/mcl-0078-act-1909-0278/` |
| 79 | Villages | 2 | 3 | 2026-03-26 | `code/mcl-0079-act-1913-0127/` .. `code/mcl-0079-act-1925-0180/` |
| 81 | Fourth class cities | 1 | 363 | 2026-01-13 | `code/mcl-0081-act-1895-0215/` |
| 117 | Home rule cities | 1 | 89 | 2026-03-20 | `code/mcl-0117-act-1909-0279/` |
| 119 | Metropolitan districts | 2 | 35 | 2026-03-20 | `code/mcl-0119-act-1929-0312/` .. `code/mcl-0119-act-1939-0147/` |
| 120 | Port districts | 4 | 82 | 2025-05-06 | `code/mcl-0120-act-1925-0234/` .. `code/mcl-0120-act-2022-0159/` |
| 123 | Local government | 69 | 476 | 2026-03-23 | `code/mcl-0123-act-1883-0038/` .. `code/mcl-0123-act-2018-0493/` |
| 124 | Municipalities | 19 | 279 | 2026-03-25 | `code/mcl-0124-act-1951-0035/` .. `code/mcl-0124-act-e-r-o-no-2014-0003/` |
| 125 | Planning, housing, and zoning | 77 | 1423 | 2026-03-20 | `code/mcl-0125-act-1945-0281/` .. `code/mcl-0125-act-2018-0057/` |
| 128 | Cemeteries | 12 | 65 | 2026-03-26 | `code/mcl-0128-act-1937-0215/` .. `code/mcl-0128-act-1909-0272/` |
| 129 | Public funds | 20 | 120 | 2026-03-20 | `code/mcl-0129-act-1932-0040/` .. `code/mcl-0129-act-2012-0517/` |
| 141 | Municipal financing | 49 | 636 | 2026-01-13 | `code/mcl-0141-act-1913-0042/` .. `code/mcl-0141-act-2001-0034/` |
| 168 | Michigan election law | 1 | 1130 | 2025-05-06 | `code/mcl-0168-act-1954-0116/` |
| 169 | Campaign financing and advertising | 2 | 82 | 2026-01-13 | `code/mcl-0169-act-1976-0388/` .. `code/mcl-0169-act-2023-0282/` |
| 200 | Miscellaneous election acts | 2 | 9 | 2026-03-23 | `code/mcl-0200-act-1921-0144/` .. `code/mcl-0200-act-1954-0043/` |
| 201 | Vacancies in office | 4 | 24 | 2026-03-28 | `code/mcl-0201-act-r-s-of-1846/` .. `code/mcl-0201-act-1879-0190/` |
| 205 | Taxation | 14 | 386 | 2026-03-26 | `code/mcl-0205-act-1941-0122/` .. `code/mcl-0205-act-2025-0023/` |
| 206 | Income tax act of 1967 | 12 | 303 | 2026-02-07 | `code/mcl-0206-act-1967-0281/` .. `code/mcl-0206-act-2018-0257/` |
| 207 | Taxation | 20 | 424 | 2026-01-23 | `code/mcl-0207-act-1905-0282/` .. `code/mcl-0207-act-2000-0403/` |
| 208 | Business tax | 2 | 99 | 2026-01-15 | `code/mcl-0208-act-2006-0325/` .. `code/mcl-0208-act-2007-0036/` |
| 209 | State assessment and equalization | 6 | 23 | 2026-03-24 | `code/mcl-0209-act-1911-0044/` .. `code/mcl-0209-act-1925-0155/` |
| 211 | Taxation of real and personal property | 43 | 513 | 2026-01-16 | `code/mcl-0211-act-1893-0206/` .. `code/mcl-0211-act-2023-0108/` |
| 213 | Condemnation | 14 | 130 | 2026-04-16 | `code/mcl-0213-act-1911-0236/` .. `code/mcl-0213-act-1966-0295/` |
| 220 | General highway law | 1 | 113 | 2026-03-30 | `code/mcl-0220-act-1909-0283/` |
| 247 | Highways | 32 | 323 | 2026-03-24 | `code/mcl-0247-act-1927-0341/` .. `code/mcl-0247-act-1993-0069/` |
| 249 | Highways | 2 | 7 | 2026-01-16 | `code/mcl-0249-act-1917-0099/` .. `code/mcl-0249-act-1931-0096/` |
| 250 | Highways | 11 | 226 | 2026-03-24 | `code/mcl-0250-act-1925-0017/` .. `code/mcl-0250-act-2001-0142/` |
| 252 | Highways | 7 | 86 | 2026-03-24 | `code/mcl-0252-act-1925-0381/` .. `code/mcl-0252-act-1972-0106/` |
| 254 | Bridges | 11 | 142 | 2026-01-31 | `code/mcl-0254-act-1925-0354/` .. `code/mcl-0254-act-1966-0013/` |
| 255 | Ferries | 2 | 13 | 2026-03-31 | `code/mcl-0255-act-r-s-of-1846/` .. `code/mcl-0255-act-1943-0150/` |
| 256 | Motor vehicles | 5 | 54 | 2026-03-25 | `code/mcl-0256-act-1931-0191/` .. `code/mcl-0256-act-2006-0384/` |
| 257 | Motor vehicles | 18 | 1088 | 2026-03-23 | `code/mcl-0257-act-1949-0300/` .. `code/mcl-0257-act-2024-0223/` |
| 259 | Aviation | 11 | 277 | 2026-03-20 | `code/mcl-0259-act-1945-0327/` .. `code/mcl-0259-act-1970-0073/` |
| 279 | Drains | 1 | 8 | 2026-03-30 | `code/mcl-0279-act-1953-0157/` |
| 280 | Drain code of 1956 | 1 | 312 | 2026-03-20 | `code/mcl-0280-act-1956-0040/` |
| 281 | Lakes and rivers | 1 | 1 | 2026-03-30 | `code/mcl-0281-act-1961-0053/` |
| 282 | Soil conservation | 1 | 1 | 2026-03-24 | `code/mcl-0282-act-e-r-o-no-1995-0015/` |
| 285 | Agriculture | 19 | 147 | 2026-01-23 | `code/mcl-0285-act-1921-0013/` .. `code/mcl-0285-act-2012-0487/` |
| 286 | Agricultural industry | 25 | 219 | 2026-03-21 | `code/mcl-0286-act-1959-0221/` .. `code/mcl-0286-act-2012-0411/` |
| 287 | Animal industry | 24 | 347 | 2026-01-14 | `code/mcl-0287-act-1974-0093/` .. `code/mcl-0287-act-2000-0274/` |
| 288 | Dairy industry | 2 | 119 | 2026-01-30 | `code/mcl-0288-act-2001-0266/` .. `code/mcl-0288-act-2001-0267/` |
| 289 | Pure foods and standards | 8 | 164 | 2026-03-26 | `code/mcl-0289-act-1893-0211/` .. `code/mcl-0289-act-2000-0092/` |
| 290 | Weights, measures, and standards | 23 | 253 | 2026-01-26 | `code/mcl-0290-act-1929-0017/` .. `code/mcl-0290-act-1994-0184/` |
| 299 | Natural resources | 5 | 5 | 2026-03-30 | `code/mcl-0299-act-e-r-o-no-1973-0002/` .. `code/mcl-0299-act-e-r-o-no-1995-0003/` |
| 300 | Fish and game | 1 | 2 | 2026-03-30 | `code/mcl-0300-act-1986-0109/` |
| 308 | Commercial fishing | 1 | 3 | 2026-01-17 | `code/mcl-0308-act-1935-0179/` |
| 317 | Game breeding and protection | 8 | 30 | 2026-01-12 | `code/mcl-0317-act-1955-0189/` .. `code/mcl-0317-act-1933-0164/` |
| 319 | Oil, gas, and minerals | 1 | 10 | 2026-01-23 | `code/mcl-0319-act-1941-0178/` |
| 322 | State lands | 22 | 124 | 2026-03-26 | `code/mcl-0322-act-1941-0230/` .. `code/mcl-0322-act-1959-0066/` |
| 323 | Water resources | 1 | 3 | 2026-03-21 | `code/mcl-0323-act-1949-0222/` |
| 324 | Natural resources and environmental protection | 30 | 3298 | 2026-03-24 | `code/mcl-0324-act-1994-0451/` .. `code/mcl-0324-act-e-r-o-no-2019-0001/` |
| 325 | Health | 6 | 82 | 2026-03-20 | `code/mcl-0325-act-1978-0312/` .. `code/mcl-0325-act-e-r-o-no-1991-0010/` |
| 326 | Vital statistics | 1 | 2 | 2026-03-25 | `code/mcl-0326-act-1931-0035/` |
| 327 | Local health boards | 1 | 1 | 2026-01-11 | `code/mcl-0327-act-1861-0215/` |
| 328 | Dead human bodies | 2 | 29 | 2026-01-27 | `code/mcl-0328-act-1954-0070/` .. `code/mcl-0328-act-1986-0255/` |
| 330 | Mental health code | 4 | 509 | 2026-03-23 | `code/mcl-0330-act-1974-0258/` .. `code/mcl-0330-act-e-r-o-no-1996-0001/` |
| 331 | Hospitals | 13 | 217 | 2026-03-21 | `code/mcl-0331-act-1945-0047/` .. `code/mcl-0331-act-1987-0230/` |
| 333 | Health | 51 | 2185 | 2026-03-24 | `code/mcl-0333-act-1978-0606/` .. `code/mcl-0333-act-2020-0220/` |
| 336 | Air pollution | 1 | 7 | 2026-01-21 | `code/mcl-0336-act-1976-0384/` |
| 338 | Professions and occupations | 23 | 310 | 2026-03-25 | `code/mcl-0338-act-1972-0099/` .. `code/mcl-0338-act-2010-0370/` |
| 339 | Occupational code | 4 | 490 | 2026-03-30 | `code/mcl-0339-act-1980-0299/` .. `code/mcl-0339-act-e-r-o-no-2017-0001/` |
| 380 | The revised school code | 3 | 706 | 2026-01-17 | `code/mcl-0380-act-1976-0451/` .. `code/mcl-0380-act-2023-0154/` |
| 388 | Schools and school aid | 42 | 896 | 2026-03-23 | `code/mcl-0388-act-1969-0226/` .. `code/mcl-0388-act-2022-0180/` |
| 389 | Community colleges | 2 | 106 | 2026-03-21 | `code/mcl-0389-act-1966-0331/` .. `code/mcl-0389-act-1969-0039/` |
| 390 | Universities and colleges | 82 | 525 | 2026-03-25 | `code/mcl-0390-act-1851-0151/` .. `code/mcl-0390-act-2020-0366/` |
| 393 | Deaf and blind | 6 | 62 | 2026-02-04 | `code/mcl-0393-act-1937-0263/` .. `code/mcl-0393-act-1982-0204/` |
| 395 | Vocational training | 7 | 36 | 2026-03-23 | `code/mcl-0395-act-1964-0232/` .. `code/mcl-0395-act-2024-0256/` |
| 397 | Libraries | 20 | 176 | 2026-03-30 | `code/mcl-0397-act-1982-0540/` .. `code/mcl-0397-act-1982-0455/` |
| 399 | Historical records and sites | 18 | 118 | 2026-01-15 | `code/mcl-0399-act-1927-0054/` .. `code/mcl-0399-act-2016-0469/` |
| 400 | Social services | 40 | 624 | 2026-01-22 | `code/mcl-0400-act-1939-0280/` .. `code/mcl-0400-act-e-r-o-no-1995-0017/` |
| 401 | The poor law | 1 | 24 | 2026-03-21 | `code/mcl-0401-act-1925-0146/` |
| 404 | Welfare and charity | 4 | 17 | 2026-03-24 | `code/mcl-0404-act-1929-0178/` .. `code/mcl-0404-act-1907-0068/` |
| 408 | Labor | 33 | 343 | 2026-03-24 | `code/mcl-0408-act-e-r-o-no-1999-0001/` .. `code/mcl-0408-act-2023-0010/` |
| 409 | Youth employment | 4 | 69 | 2026-01-22 | `code/mcl-0409-act-1978-0090/` .. `code/mcl-0409-act-1984-0022/` |
| 418 | Worker's disability compensation | 4 | 183 | 2026-03-24 | `code/mcl-0418-act-e-r-o-no-1986-0003/` .. `code/mcl-0418-act-1969-0317/` |
| 419 | Miscellaneous labor laws | 4 | 16 | 2026-03-21 | `code/mcl-0419-act-1909-0104/` .. `code/mcl-0419-act-1927-0019/` |
| 421 | Employment security | 7 | 166 | 2026-01-31 | `code/mcl-0421-act-1936-0001/` .. `code/mcl-0421-act-1982-0048/` |
| 423 | Labor disputes and employment relations | 8 | 120 | 2026-03-20 | `code/mcl-0423-act-1939-0176/` .. `code/mcl-0423-act-1978-0397/` |
| 425 | Mines | 2 | 15 | 2026-03-22 | `code/mcl-0425-act-1911-0163/` .. `code/mcl-0425-act-1967-0091/` |
| 426 | Forest products | 2 | 11 | 2026-03-23 | `code/mcl-0426-act-1879-0238/` .. `code/mcl-0426-act-r-s-of-1846/` |
| 427 | Hotels | 4 | 28 | 2026-03-26 | `code/mcl-0427-act-1913-0188/` .. `code/mcl-0427-act-2001-0125/` |
| 429 | Brands, labels, and trademarks | 6 | 37 | 2026-03-23 | `code/mcl-0429-act-1969-0242/` .. `code/mcl-0429-act-1975-0317/` |
| 430 | Names, titles, insignia, and emblems | 5 | 20 | 2026-03-23 | `code/mcl-0430-act-1927-0281/` .. `code/mcl-0430-act-1911-0046/` |
| 431 | Racing, boxing, and exhibitions | 3 | 51 | 2026-03-21 | `code/mcl-0431-act-r-s-of-1846/` .. `code/mcl-0431-act-1995-0279/` |
| 432 | Gaming | 9 | 205 | 2026-03-20 | `code/mcl-0432-act-1972-0239/` .. `code/mcl-0432-act-2019-0157/` |
| 433 | Animals running at large | 7 | 47 | 2026-02-15 | `code/mcl-0433-act-1976-0328/` .. `code/mcl-0433-act-1974-0057/` |
| 434 | Lost and unclaimed property | 3 | 20 | 2026-02-07 | `code/mcl-0434-act-1987-0273/` .. `code/mcl-0434-act-1979-0214/` |
| 435 | Sundays and holidays | 27 | 40 | 2026-04-02 | `code/mcl-0435-act-r-s-of-1846/` .. `code/mcl-0435-act-2024-0069/` |
| 436 | Alcoholic beverages | 2 | 189 | 2026-03-23 | `code/mcl-0436-act-1913-0068/` .. `code/mcl-0436-act-1998-0058/` |
| 438 | Money and interest | 6 | 19 | 2026-03-25 | `code/mcl-0438-act-r-s-of-1846/` .. `code/mcl-0438-act-1861-0140/` |
| 440 | Uniform commercial code | 1 | 638 | 2025-03-11 | `code/mcl-act-1962-0174/` |
| 441 | Fiduciary security transfers | 1 | 12 | 2026-03-26 | `code/mcl-0441-act-1959-0239/` |
| 442 | Sales | 4 | 45 | 2026-03-30 | `code/mcl-0442-act-1961-0039/` .. `code/mcl-0442-act-1987-0040/` |
| 443 | Uniform warehouse receipts act | 1 | 8 | 2026-03-25 | `code/mcl-0443-act-1909-0303/` |
| 444 | Warehouses | 2 | 22 | 2026-02-08 | `code/mcl-0444-act-1895-0220/` .. `code/mcl-0444-act-1905-0147/` |
| 445 | Trade and commerce | 97 | 775 | 2026-01-19 | `code/mcl-0445-act-1907-0101/` .. `code/mcl-0445-act-2018-0186/` |
| 446 | Business regulation | 8 | 67 | 2026-03-26 | `code/mcl-0446-act-r-s-of-1846/` .. `code/mcl-0446-act-1917-0273/` |
| 447 | Foreign trade | 8 | 38 | 2026-03-26 | `code/mcl-0447-act-1963-0154/` .. `code/mcl-0447-act-e-r-o-no-1994-0003/` |
| 449 | Partnerships | 7 | 157 | 2026-02-02 | `code/mcl-0449-act-1917-0072/` .. `code/mcl-0449-act-1982-0213/` |
| 450 | Corporations | 18 | 845 | 2025-03-11 | `code/mcl-act-1931-0327/` .. `code/mcl-act-1993-0023/` |
| 451 | Securities, real estate, and debt management | 7 | 143 | 2026-03-21 | `code/mcl-0451-act-1935-0013/` .. `code/mcl-0451-act-2008-0551/` |
| 453 | Agricultural associations | 18 | 65 | 2026-03-30 | `code/mcl-0453-act-1875-0068/` .. `code/mcl-0453-act-1887-0041/` |
| 454 | Trade and labor associations | 6 | 42 | 2026-01-18 | `code/mcl-0454-act-1857-0188/` .. `code/mcl-0454-act-1891-0028/` |
| 455 | Summer resort and park associations | 8 | 103 | 2026-02-07 | `code/mcl-0455-act-1897-0230/` .. `code/mcl-0455-act-1911-0161/` |
| 456 | Cemetery associations | 8 | 109 | 2026-03-26 | `code/mcl-0456-act-1855-0087/` .. `code/mcl-0456-act-1968-0251/` |
| 457 | Fraternal associations | 46 | 324 | 2026-04-01 | `code/mcl-0457-act-1871-0134/` .. `code/mcl-0457-act-1917-0055/` |
| 458 | Ecclesiastical corporations | 19 | 170 | 2026-03-20 | `code/mcl-0458-act-1867-0207/` .. `code/mcl-0458-act-1949-0265/` |
| 460 | Public utilities | 26 | 375 | 2026-03-30 | `code/mcl-0460-act-1939-0003/` .. `code/mcl-0460-act-2018-0365/` |
| 462 | Railroads | 4 | 151 | 2026-03-23 | `code/mcl-0462-act-1909-0300/` .. `code/mcl-0462-act-1993-0354/` |
| 472 | Street railways | 1 | 2 | 2026-03-20 | `code/mcl-0472-act-1891-0067/` |
| 473 | Consolidated public utility companies | 5 | 13 | 2026-03-23 | `code/mcl-0473-act-1891-0197/` .. `code/mcl-0473-act-1903-0061/` |
| 474 | State transportation | 3 | 58 | 2026-03-31 | `code/mcl-0474-act-2012-0341/` .. `code/mcl-0474-act-1982-0432/` |
| 475 | Motor carrier act | 1 | 78 | 2026-03-20 | `code/mcl-0475-act-1933-0254/` |
| 480 | Motor carrier safety | 1 | 28 | 2026-02-26 | `code/mcl-0480-act-1963-0181/` |
| 482 | Bills of lading | 1 | 9 | 2026-03-23 | `code/mcl-0482-act-1911-0165/` |
| 483 | Oil, gas, and brine lines | 3 | 42 | 2026-01-18 | `code/mcl-0483-act-1929-0016/` .. `code/mcl-0483-act-1969-0165/` |
| 484 | Telephone, telegraph, and radio | 14 | 284 | 2026-05-08 | `code/mcl-0484-act-1883-0129/` .. `code/mcl-0484-act-e-r-o-no-2009-0035/` |
| 485 | Canal, harbor, and river improvement companies | 4 | 70 | 2026-03-24 | `code/mcl-0485-act-1875-0233/` .. `code/mcl-0485-act-1889-0188/` |
| 486 | Water and power companies | 9 | 107 | 2026-01-25 | `code/mcl-0486-act-1863-0232/` .. `code/mcl-0486-act-1956-0006/` |
| 487 | Financial institutions | 16 | 499 | 2026-03-25 | `code/mcl-0487-act-1925-0349/` .. `code/mcl-0487-act-1999-0276/` |
| 488 | Electronic funds transfers | 1 | 31 | 2026-03-26 | `code/mcl-0488-act-1978-0322/` |
| 489 | Savings and loan associations | 1 | 3 | 2026-03-23 | `code/mcl-0489-act-1964-0156/` |
| 490 | Credit unions | 3 | 113 | 2026-01-26 | `code/mcl-0490-act-1968-0041/` .. `code/mcl-0490-act-2003-0215/` |
| 492 | Installment sales of motor vehicles | 3 | 49 | 2026-03-28 | `code/mcl-0492-act-2009-0229/` .. `code/mcl-0492-act-1969-0217/` |
| 493 | Regulatory loans | 4 | 122 | 2026-03-23 | `code/mcl-0493-act-1939-0021/` .. `code/mcl-0493-act-1984-0379/` |
| 500 | Insurance code of 1956 | 1 | 1843 | 2026-03-30 | `code/mcl-0500-act-1956-0218/` |
| 550 | General insurance laws | 22 | 372 | 2026-03-21 | `code/mcl-0550-act-1933-0066/` .. `code/mcl-0550-act-2000-0499/` |
| 551 | Marriage | 7 | 48 | 2026-03-23 | `code/mcl-0551-act-r-s-of-1846/` .. `code/mcl-0551-act-1964-0155/` |
| 552 | Divorce | 11 | 286 | 2026-03-23 | `code/mcl-0552-act-r-s-of-1846/` .. `code/mcl-0552-act-2015-0255/` |
| 554 | Real and personal property | 24 | 260 | 2025-03-11 | `code/mcl-act-r-s-of-1846-3/` .. `code/mcl-act-2022-0115/` |
| 555 | Uses and trusts | 5 | 89 | 2026-03-26 | `code/mcl-0555-act-r-s-of-1846/` .. `code/mcl-0555-act-2004-0159/` |
| 556 | Powers of appointment | 2 | 73 | 2026-03-22 | `code/mcl-0556-act-1967-0224/` .. `code/mcl-0556-act-2023-0187/` |
| 557 | Property of husband and wife | 9 | 51 | 2026-02-07 | `code/mcl-0557-act-1981-0216/` .. `code/mcl-0557-act-1975-0289/` |
| 558 | Estates in dower | 4 | 27 | 2026-03-25 | `code/mcl-0558-act-r-s-of-1846/` .. `code/mcl-0558-act-1939-0105/` |
| 559 | Condominiums | 2 | 142 | 2026-03-20 | `code/mcl-0559-act-1978-0059/` .. `code/mcl-0559-act-2024-0068/` |
| 560 | Subdivision control act of 1967 | 1 | 132 | 2026-01-26 | `code/mcl-0560-act-1967-0288/` |
| 561 | Loss or destruction of public records | 1 | 15 | 2026-02-03 | `code/mcl-0561-act-1944-0052/` |
| 565 | Conveyances of real property | 39 | 201 | 2025-03-11 | `code/mcl-act-r-s-of-1846-5/` .. `code/mcl-act-2022-0006/` |
| 566 | Fraudulent conveyances and contracts | 8 | 46 | 2026-03-24 | `code/mcl-0566-act-1941-0238/` .. `code/mcl-0566-act-1937-0331/` |
| 567 | Escheats | 1 | 54 | 2026-03-24 | `code/mcl-0567-act-1995-0029/` |
| 570 | Liens | 13 | 188 | 2026-03-25 | `code/mcl-0570-act-1905-0187/` .. `code/mcl-0570-act-1980-0497/` |
| 600 | Revised judicature act of 1961 | 2 | 1786 | 2026-03-24 | `code/mcl-0600-act-1961-0236/` .. `code/mcl-0600-act-2024-0047/` |
| 691 | Judiciary | 28 | 247 | 2026-03-20 | `code/mcl-0691-act-1963-0227/` .. `code/mcl-0691-act-2025-0052/` |
| 700 | Estates and protected individuals code | 3 | 563 | 2026-02-04 | `code/mcl-0700-act-2016-0059/` .. `code/mcl-0700-act-1998-0386/` |
| 701 | Probate code | 1 | 179 | 2025-05-06 | `code/mcl-0701-act-1939-0288/` |
| 720 | Probate | 5 | 45 | 2026-03-25 | `code/mcl-0720-act-1947-0194/` .. `code/mcl-0720-act-1963-0214/` |
| 722 | Children | 43 | 525 | 2026-03-23 | `code/mcl-0722-act-1968-0293/` .. `code/mcl-0722-act-2024-0124/` |
| 725 | Municipal courts of record | 3 | 4 | 2026-01-26 | `code/mcl-0725-act-1917-0221/` .. `code/mcl-0725-act-1953-0085/` |
| 729 | Police courts | 1 | 17 | 2026-03-26 | `code/mcl-0729-act-1953-0017/` |
| 730 | Justice courts and municipal courts | 5 | 79 | 2026-05-10 | `code/mcl-0730-act-1929-0288/` .. `code/mcl-0730-act-1990-0217/` |
| 750 | Michigan penal code | 1 | 900 | 2025-03-11 | `code/mcl-act-1931-0328/` |
| 752 | Crimes and offenses | 37 | 202 | 2026-03-22 | `code/mcl-0752-act-1980-0201/` .. `code/mcl-0752-act-e-r-o-no-2014-0001/` |
| 760 | Code of criminal procedure | 1 | 672 | 2026-01-10 | `code/mcl-0760-act-1927-0175/` |
| 780 | Criminal procedure | 28 | 343 | 2026-03-21 | `code/mcl-0780-act-1937-0144/` .. `code/mcl-0780-act-2013-0093/` |
| 791 | Department of corrections | 9 | 181 | 2026-03-20 | `code/mcl-0791-act-1953-0232/` .. `code/mcl-0791-act-e-r-o-no-1995-0014/` |
| 798 | Corrections | 4 | 20 | 2026-10-04 | `code/mcl-0798-act-1988-0287/` .. `code/mcl-0798-act-1974-0386/` |
| 800 | Prisons | 10 | 65 | 2026-03-21 | `code/mcl-0800-act-1893-0118/` .. `code/mcl-0800-act-e-r-o-no-1993-0004/` |
| 801 | Jails and workhouses | 10 | 117 | 2026-03-23 | `code/mcl-0801-act-r-s-of-1846/` .. `code/mcl-0801-act-2006-0088/` |
| 803 | Youth training and rehabilitation | 2 | 21 | 2026-01-23 | `code/mcl-0803-act-1988-0073/` .. `code/mcl-0803-act-1974-0150/` |
| 830 | State building programs | 2 | 23 | 2026-03-21 | `code/mcl-0830-act-1951-0004/` .. `code/mcl-0830-act-1964-0183/` |

**Source.** The Michigan Compiled Laws chapter files (XML) published by the [Michigan Legislature](https://www.legislature.mi.gov/), read from Internet Archive captures of those files. English. Only the section number, catch line, body text (including tables and paragraph headings) and the section's History line are taken; the Editor's notes and Commentary (case annotations) are not.

## Dates

The Legislature's files carry the current text only. Each Act is therefore one version, "oldest version available", dated by the day of the Internet Archive capture of its chapter file (the file states no currency date): 2025-03-11 for the five chapters of the first build, and the newest capture of each file for the chapters added on 2026-11-10. The XML lists the Acts that amended each section and their effective dates, but the earlier texts are not available, so that list is not history here; later builds will add later versions on top.

## How it is checked

Every version is read back from git on the day it took effect and on the day before (`tools/check_repo.py`) and must match `corpus.json` and its parts; the results are in `REPRODUCE.md`. Each added chapter was also compared with its source file: every section in the file has a file here, and its letters and digits equal the file's.

## What "author" means

The author of an original law commit is the law that made the change, with an e-mail address that cannot exist. Current snapshots without a credited amending law are credited to the publisher as "oldest version available". Later additions of historical snapshots are labelled correction commits. The committer is always Lexifina.

## Limits

Chapters whose file the Internet Archive does not hold are not included yet; the Public Acts are not included. The earlier snapshots are a partial historical record; intermediate amendments and complete act histories are not represented. An older snapshot of Act 114 of 1984 in chapter 3 is not included because its section text did not pass source comparison. The five chapters of the first build (440, 450, 554, 565, 750) were first read with a reader that dropped tables, paragraph headings and some paragraph numbers in 86 sections; correction commits (`Kind: correction`, 2026-11-10) give their full text for the same day.
