1. Find the name and role of all employees who have not been assigned to a building 
SELECT name, role FROM employees WHERE building IS NULL;

2. Find the names of the buildings that hold no employees
SELECT a.building_name FROM buildings a LEFT JOIN employees b ON a.building_name = b.building WHERE b.role IS NULL;