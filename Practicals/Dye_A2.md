# Grant Dye
## 1. dice simulation
#making results replicable 
set.seed(123)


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
topic <- grade$Project_Topic
present <- grade$Project_Proposal_Pres
report <- grade$Project_Final_Report
f_present <- grade$Project_Final_Pres
#creating variables for calculation 

prac <- rowMeans(grade[, grep("^Practical_", names(grade))], na.rm = TRUE)
assi <- rowMeans(grade[, grep("^Assignment_", names(grade))], na.rm = TRUE)
peer <- rowMeans(grade[, grep("^PeerGrading_", names(grade))], na.rm = TRUE)
proj <- (topic * 0.05 + present * 0.1 + report * 0.425 + f_present * 0.425)

#calculating final grade   
final_grade <- (0.4 * prac + 0.15 * assi + 0.15 * peer + 0.3 * proj)

#add final grade tonew column
grade$final_grade <- final_grade

#save table and new column
write.csv(grade, "IntroBiolcomp-2026/Assignment2/2214_Grades_final.csv", row.names = FALSE)
### loop


