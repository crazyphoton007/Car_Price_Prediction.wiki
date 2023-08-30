library(data.table)
for (j in names(h2h.match.df.final2)) {
    set(h2h.match.df.final2, which(is.na(h2h.match.df.final2[[j]])), j, value = "")
}
