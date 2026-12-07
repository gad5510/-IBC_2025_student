# Grant Dye
## 1. dice simulation
#making results replicable 
set.seed(123)

```
#number of rolls 
n <- 1000
#function 
dice_prob <- function(n){

#creating 2 simulations that represent 2 di
 di <- sample(1:6, size = n, replace = TRUE)
 die <- sample(1:6, size = n, replace = TRUE)

#printing if the two dice are above, below, or equal to 7
 add <- (die + di)

#counting 
 results <- ifelse(add < 7, "below", ifelse(add == 7, "equal","above"))

#table
 table(results)
#percentage
 prop.table(table(results))}

#getting close values
p <- dice_prob(1000000)

p_b <- p["below"]
p_e <- p["equal"]

#calculating the streak probability of friend
p_streak <- p_b^3 * p_e^2

#probability -> 0.002013 (0.2 percent, 1 in 500)

## 2. Calculating final grades
### vectorizing 
grade <- read.csv("IntroBiolcomp-2026/Assignment2/2214_Grades_sim.csv")

#timing the vector
system.time(for (r in 1:1000) {
#project calculations
topic <- grade$Project_Topic
present <- grade$Project_Proposal_Pres
report <- grade$Project_Final_Report
f_present <- grade$Project_Final_Pres

#creating variables for calculation, finding all assignments, grouping, and averaging 

prac <- rowMeans(grade[, grep("^Practical_", names(grade))], na.rm = TRUE)
assi <- rowMeans(grade[, grep("^Assignment_", names(grade))], na.rm = TRUE)
peer <- rowMeans(grade[, grep("^PeerGrading_", names(grade))], na.rm = TRUE)
proj <- (topic * 0.05 + present * 0.1 + report * 0.425 + f_present * 0.425)

#calculating final grade   
final_grade <- (0.4 * prac + 0.15 * assi + 0.15 * peer + 0.3 * proj)

#add final grade to new column
grade$final_grade <- final_grade
})
#save table and new column
write.csv(grade, "IntroBiolcomp-2026/Assignment2/2214_Grades_final.csv", row.names = FALSE)
```
### loop
```
#opening table
grade <- read.csv("IntroBiolcomp-2026/Assignment2/2214_Grades_sim.csv")
 
#system time 
system.time(for (r in 1:1000) {

#creating variables for calculation 

prac <- grep("^Practical_", names(grade), value = TRUE)
assi <- grep("^Assignment_", names(grade), value = TRUE)
peer <- grep("^PeerGrading_", names(grade), value = TRUE)

#project calculations
topic <- grade$Project_Topic
present <- grade$Project_Proposal_Pres
report <- grade$Project_Final_Report
f_present <- grade$Project_Final_Pres

#empty column 
grade$final_grade <- NA

#loop

for (i in 1:nrow(grade)) {
  s <- grade[i, ]
  #mean of grades and assignments 
  prac_m <- mean(unlist(s[prac]))
  assi_m <- mean(unlist(s[assi]))
  peer_m <- mean(unlist(s[peer]))
  proj <- (topic[i] * 0.05 + present[i] * 0.1 + report[i] * 0.425 + f_present[i] * 0.425)
  
  #calculating final grade 
  
  grade$final_grade[i] <- (0.4 * prac_m + 0.15 * assi_m + 0.15 * peer_m + 0.3 * proj)
  
}
})
#viewing if everything calculated 
head(grade)
```

### c 
#vector = user  system elapsed 
#.       0.381   0.002   0.391 

#loop = user  system elapsed 
#.     4.823   0.042   5.136 

#vector was undoubtedly faster 

### d
```
grade <- read.csv("IntroBiolcomp-2026/Assignment2/2214_Grades_sim.csv")
 
#system time 
system.time(for (r in 1:1000) {

#creating variables for calculation 

prac <- grep("^Practical_", names(grade), value = TRUE)
assi <- grep("^Assignment_", names(grade), value = TRUE)
peer <- grep("^PeerGrading_", names(grade), value = TRUE)

#project 
topic <- grade$Project_Topic
present <- grade$Project_Proposal_Pres
report <- grade$Project_Final_Report
f_present <- grade$Project_Final_Pres

#empty column 
grade$final_grade <- NA

#loop

for (i in 1:nrow(grade)) {
  s <- grade[i, ]
  #mean of grades and assignments 
  prac_m <- mean(unlist(s[prac]))
  assi_m <- mean(unlist(s[assi]))
  peer_m <- mean(unlist(s[peer]))
  proj <- (topic[i] * 0.05 + present[i] * 0.1 + report[i] * 0.425 + f_present[i] * 0.425)
  
  #calculating final grade 
  
  grade$final_grade[i] <- (0.4 * prac_m + 0.15 * assi_m + 0.15 * peer_m + 0.3 * proj)
  
}
})

#letter grading 
letter_grade <- function(g){
  if (g >= 93){
    return("A")
  } else if (g >= 90){
    return("-A")
  } else if (g >= 87){
    return("B+")
  } else if (g >= 83){
    return("B")
  } else if (g >= 80){
    return("-B")
  } else if (g >= 77){
    return("+C")
  } else if (g >= 73){
    return("C")
  } else if (g >= 70){
    return("-C")
  } else if (g >= 67){
    return("+D")
  } else if (g >= 73){
    return("D")
  } else if (g >= 60){
    return("-D")
  } else if (g >= 0){
    return("F")
  }}

#adding column creating empty column 
grade$letter <- NA

#loop for grade letter 
for (i in 1:nrow(grade)) {
  grade$letter[i] <- letter_grade(grade$final_grade[i])
  
}
#viewing 
head(grade)```
```
## 3  Parallelize that!

```
#logging in to cluster 
$ ssh gad5510@tinkercliffs.arc.vt.edu
#going to file
$ cd /scratch/marquezlab/BIOL2214
#making file
$ mkdir GrantDyeA2
#directing to file
$ cd GrantDyeA2

#Testing, submitting one job  
$ sample=$(head -n 1 ../SampleList.txt)
sbatch --cpus-per-task=2 --mem=8G --time=04:00:00 --account=biol2214 --partition=normal_q --export=ALL,sample=$sample --job-name=$sample --output=$sample.log ../download_clean_qc.sh

#creating loop for remaining 57 accessions 
$ for sample in `tail -n +2 ../SampleList.txt`; do
$ sbatch --cpus-per-task=2 --mem=8G --time=04:00:00 --account=biol2214 --partition=normal_q --export=ALL,sample=$sample --job-name=$sample --output=$sample.log ../download_clean_qc.sh
done

$ exit
```

