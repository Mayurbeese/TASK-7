# TASK-7
Objective: Learn to create and use views

Deliverables: View definitions and usage examples

1.Use CREATE VIEW with complex SELECT
2.Use views for abstraction and security

Outcome:     Understand reusable SQL logic

Step 1 – Sample Tables
-- Customers table
CREATE TABLE Customers (
    CustomerID INTEGER PRIMARY KEY,
    Name TEXT,
    Email TEXT,
    City TEXT
);

-- Orders table
CREATE TABLE Orders (
    OrderID INTEGER PRIMARY KEY,
    CustomerID INTEGER,
    Product TEXT,
    Amount REAL,
    OrderDate DATE,
    FOREIGN KEY (CustomerID) REFERENCES Customers(CustomerID)
);

-- Insert sample data
INSERT INTO Customers (Name, Email, City) VALUES
('Alice', 'alice@example.com', 'Delhi'),
('Bob', 'bob@example.com', 'Mumbai'),
('Charlie', 'charlie@example.com', 'Bangalore');

INSERT INTO Orders (CustomerID, Product, Amount, OrderDate) VALUES
(1, 'Laptop', 80000, '2025-05-01'),
(1, 'Mouse', 1200, '2025-05-03'),
(2, 'Phone', 35000, '2025-06-10'),
(3, 'Keyboard', 2500, '2025-06-15'),
(3, 'Monitor', 15000, '2025-06-20');

Step 2 – CREATE VIEW with Complex SELECT
CREATE VIEW CustomerPurchaseSummary AS
SELECT 
    c.CustomerID,
    c.Name,
    c.City,
    COUNT(o.OrderID) AS TotalOrders,
    SUM(o.Amount) AS TotalSpent,
    ROUND(AVG(o.Amount), 2) AS AvgOrderValue
FROM Customers c
JOIN Orders o ON c.CustomerID = o.CustomerID
GROUP BY c.CustomerID, c.Name, c.City
HAVING SUM(o.Amount) > 2000; -- Only show customers who spent more than 2000

Step 3 – Using the View
-- See the summarized purchase data
SELECT * FROM CustomerPurchaseSummary;

-- Filter further
SELECT * FROM CustomerPurchaseSummary
WHERE City = 'Delhi';

Step 4 – Views for Security
CREATE VIEW PublicCustomerOrders AS
SELECT 
    c.Name,
    c.City,
    o.Product,
    o.Amount
FROM Customers c
JOIN Orders o ON c.CustomerID = o.CustomerID;

