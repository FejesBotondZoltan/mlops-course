1)
a) Nem hagynám jóvá, mert az age nagy kardinalitású, minden érték megszorozza a metrika idősorait és a Prometheus memóriáját terheli.
b) A jelenlegi 2 idősor helyett 0–120 egész életkorral legfeljebb 121 × 2 = 242 idősor lenne.
c) A strukturált JSON log sorokba.

2)
a) Nem fogadnám el, mert a százalékokat nem lehet átlagolni.
b) histogram_quantile(0.95, sum by (le) (rate(http_request_duration_seconds_bucket[5m])))
c) A sum by (le) előbb összeadja a három replika bucket-rátáit, így a histogram_quantile az összes kérés közös eloszlásából számolja ki a helyes p95 értéket.

4)
a) Nem fogadnám el a jelenlegi felépítésben.
b) 43,2 perc (43m 12s, 0,10%-os hibakeret és 0,0144-es fast burn-rate küszöb, 99%-nál 7h 12m = 432 perc).
c) A szolgáltatás egyetlen példányban fut redundancia nélkül, így egy hibás deploy vagy újraindítás könnyen felemészti a 43,2 percet.