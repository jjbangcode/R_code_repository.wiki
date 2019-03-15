## 1.sqlite code 
### 1.1 sample code 
	library(RSQLite)
	con <- dbConnect(SQLite(), dbname = f_dir)
	dbListTables(con)
	a <- dbGetQuery(con,q1)
	dbDisconnect(con)
	
	
### 1.2 SIFT mapping code 
	library(RSQLite)
	table_search <- function(input_pos)
	{
	  for(i in 1:length(dbListTables(con)))
	  {
	    start = as.numeric(strsplit(dbListTables(con),'_')[[i]][2])
	    end = as.numeric(strsplit(dbListTables(con),'_')[[i]][3])
	    if ((start< input_pos & input_pos < end) == TRUE)
	    {
	      return(dbListTables(con)[i])
	    }
	  }
	}

	tmp = c()
	v_dat2 = v_dat1
	for(j in c(seq(1,23),"X","Y"))
	{
	  s_dat = v_dat1[which(v_dat1[,1]==as.character(j)),]
	  chr = as.numeric(j)
	  f_dir = paste('/home/starjjbang/Storage/part1/score_data/Human_CHR',chr,'.sqlite',sep='')
	  con <- dbConnect(SQLite(), dbname = f_dir)
	  for(i in 1:nrow(v_dat1))
	  {
	    #print(v_dat[i,])
	    pos = as.numeric(v_dat[i,2])
	    ref_seq = v_dat[i,4]
	    alt_seq = v_dat[i,5]
	    f_dir = paste('/home/starjjbang/Storage/part1/score_data/Human_CHR',chr,'.sqlite',sep='')
	    q = "select CHR,COORD1,NT1,NT2,SNP,AA1,AA2,SCORE from "
	    q1 = paste(q,table_search(pos)," where COORD1=",pos," and NT1 = '",ref_seq,"' and NT2='",alt_seq,"'",sep='')
	    a <- dbGetQuery(con,q1)
	    if(nrow(a)> 1)
	    {
	     tmp = rbind(tmp,c(v_dat1[i,],min(a[,8])))
	    }
	    else
	    {
	      tmp = rbind(tmp,c(v_dat1[i,],'NA'))
	    }
	  }
	  dbDisconnect(con)
	}
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
	
