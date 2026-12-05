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

# printing if the two dice are above, below, or equal to 7
 add <- (die + di)

#counting 
 results <- ifelse(add < 7, "below", ifelse(add == 7, "equal","above"))

#table
 table(results)
#percentage
 prop.table(table(results))}

# getting close values
p <- dice_prob(1000000)

p_b <- p["below"]
p_e <- p["equal"]

#calculating the streak probability of friend
p_streak <- p_b^3 * p_e^2
