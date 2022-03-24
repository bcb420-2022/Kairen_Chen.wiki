'''1. What is the top term returned in each data source?'''
* For Go biological process, it is immune response, for Reactome, it is immune system, for Wiki Pathway, it is allograft rejection, which is consider part of immune system, and commonly occur as a result of organ transplant (i.e. transplant rejection). 

'''2. How many genes are in each of the above genesets returned? (hint, in the Detailed results tab of g:profiler results if you click on the arrows next to the stats heading you will be able to see the number of genes in a term, number of genes in your query and number of genes in your query that are also in your term) '''
* I assume this is referring to the genesets of the top terms in each data source, so the number of genes in a term
* GO Biological Processes, immune responses: 1888
* Reactome, immune system: 2041
* Wiki Pathway, allograft rejection: 88
* Also I thought everyone should have the same gene query set, but it seems like everyone's top term is not necessarily the same. 

'''3. How many genes from our query are found in the above genesets?'''
* I assume this is referring to number of genes in your query that are also in the term
* GO Biological Processes, immune responses: 253
* Reactome, immune system: 221
* Wiki Pathway, allograft rejection: 32

'''4. Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?'''
* I assume this is setting the term size, which means we are only looking at terms that are associated with geneset of 5-200, I believe this means that we are looking at more specific terms.
* The result are now: GO Biological Processes, antigen processing and presentation: 127, 45; Reactome, Immunoregulatory interactions between a Lymphoid and a non-Lymphoid cell: 181, 47; Wiki Pathway, Allograft Rejection 88, 32
* Only Wiki Pathway did not change, but they still are concept that are closely associated. 

'''5. Which of the 4 ovarian cancer expression subtypes do you think this list represents?'''
* ok, I actually had no idea what this means, so I went and did some reading on that 
* Assume this means classifying histopathological (how the tissue look like under microscope), then the 4 types are, serous, clear cell, endometrioid, and mucinous (ref 1)
* but it seems like there are a lot of other classification
* HOWEVER, after reading the discussion board, the four subtypes that this question is referring to is Immuno, Mesenchymal, Proliferative and differential. Judging by the top terms, it is immuno. 

'''6. Bonus: The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with it g:profiler?'''
* This is one of the confusing things too, I reran the query with just TFEC, and it just gave me no result
* However, from other people's journal entry, it does seems like there is 
* Anyway, my answer is no and no. 
* BUT, I did it again, after the lecture, with all result turn on
* and this time it does return result, so yes, and it is associated with heat (cellular response to heat, response to heat, response to temperature stimulus), and if we limit this between 5-200, the only term were this. Also these terms only appear in GO: biological process
* I also download the gem file output from running g:profiler with the whole query (limiting to 5-200), and that yield the same results


'''References'''

# Köbel, M., Kalloger, S. E., Boyd, N., McKinney, S., Mehl, E., Palmer, C., Leung, S., Bowen, N. J., Ionescu, D. N., Rajput, A., Prentice, L. M., Miller, D., Santos, J., Swenerton, K., Gilks, C. B., & Huntsman, D. (2008). Ovarian carcinoma subtypes are different diseases: implications for biomarker studies. PLoS medicine, 5(12), e232. https://doi.org/10.1371/journal.pmed.0050232
# uh
