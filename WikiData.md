## Personalized test applied.

Applied Query:

#NumberofWomanBassGuitarists

SELECT ?age (COUNT (DISTINCT ?a) AS ?count) WHERE 
{   
    ?a wdt:P31 wd:Q5 .
    ?a wdt:P21 wd:Q6581072 .
    ?a wdt:P1303 wd:Q46185 .
   
}
  GROUP BY ?age
   ORDER BY ?age 


The result of the examination is in the link :https://w.wiki/5oXn
