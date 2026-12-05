#Grant Dye
#making results replicable 
set.seed(123)


#number of rolls 
n <- 1000

#creating 2 simulations that represent 2 dice
di <- sample(1:6, size = n, replace = TRUE)
die <- sample(1:6, size = n, replace = TRUE)

# printing if the two dice are above, below, or equal to 7
add <- (die + di)

#counting 
results <- ifelse(add < 7, "below", ifelse(add == 7, "equal","above"))

#table
table(results)
#percentage
prop.table(table(results)) * 100
