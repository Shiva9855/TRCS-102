# TRCS-102
Artificial Intelligence and Machine Learning Diary 

📔 AI/ML Diary - Day 1
📌 Topics Covered

Introduction to Python & Why We Need It

Python's Role in Backend/Legacy Systems

Python Data Types

Python Data Structures

🐍 1. Python for AI/ML
Why Python?: It has a simple, English-like syntax and offers powerful libraries (like NumPy, Pandas, Scikit-learn) specifically built for AI/ML.

Backend/Legacy Role: Python acts as a "Glue Language." It easily connects older backend systems (written in C/C++) and heavy data pipelines with modern ML algorithms.

🔢 2. Data Types
Integer (int): Numbers without decimals. Example: age = 25

Float (float): Numbers with decimals. Example: accuracy = 0.95

String (str): Text data inside quotes. Example: model_name = "LinearRegression"

Boolean (bool): Represents only True or False.

🗂️ 3. Data Structures
List []: Ordered and mutable (changeable). Allows duplicate values.

📔 AI/ML Diary - Day 2

📌 Topics CoveredDeep Dive into Advanced Data Structures (Tuple, Set, Dictionary)Python OperatorsPractical Relevance in AI/ML

🗂️ 1. Advanced Data Structures (Quick Recap & Nuances)

🔹 Tuple ()Key Concept: Ordered and Immutable (cannot be modified after creation).
AI/ML Use Case: Used to pass structural configurations that must remain constant, like input shape tensors or weights metadata.Python# Image dimensions: Height, Width, Channels (RGB)
input_shape = (224, 224, 3) 


🔹 Set {}Key Concept: Unordered collection of Unique elements. Automatically eliminates duplicates.
AI/ML Use Case: Perfect for finding unique target labels or filtering out duplicate entries during data preprocessing.Python# Extracting unique classes from a text dataset
target_classes = {"Spam", "Ham", "Spam"} # Result: {'Spam', 'Ham'}


🔹 Dictionary {Key: Value}Key Concept: Unordered, mutable collection of Key-Value pairs. Fast lookups using unique keys.
AI/ML Use Case: Extensively used for setting up model hyperparameters, training configurations, or evaluation metrics.Python# Tuning deep learning training parameters
hyperparameters = {
    "learning_rate": 0.001,
    "batch_size": 32,
    "optimizer": "Adam"
}


⚡ 2. Python OperatorsOperators are special symbols used to perform computations on variables and values. In AI/ML, these form the baseline for mathematical equations and data filtering.Operator TypeSymbolsAI/ML Practical Use CaseArithmetic+, -, *, /, //, %, **Used in feature scaling, calculating gradients, or updating weights. (** is used for squaring errors).


Comparison==, !=, >, <, >=, <=Used in filtering datasets (e.g., separating rows where Age > 30) or evaluating model threshold predictions.


Logicaland, or, notUsed to combine multiple data cleaning conditions (e.g., Income > 50k00 and Credit_Score > 700).


Assignment=, +=, -=, *=, /=Used for iterative routines, like accumulating loss values or updating optimization loops (loss += current_batch_loss).Membershipin, not inUsed to check if a specific column/feature exists inside a dataset or list.


📔 AI/ML Diary - Day 3

📌 Topics Covered

Conditional Statements (if, elif, else)

Loop Control Statements (break, continue)

Switch Case/Structural Pattern Matching in Python

🚦 1. Conditional Statements

Conditional statements allow our code to make decisions based on certain criteria. In AI/ML, these are widely used for filtering data, setting prediction thresholds, or routing model outputs.

if: Executes a block of code only if a specified condition is true.

elif (short for else if): Checks another condition if the previous conditions were false.

else: Executes if none of the above conditions are met.


🤖 AI/ML Practical Use Case:
Setting classification thresholds for a machine learning model prediction.

Python:code

prediction_probability = 0.85

if prediction_probability >= 0.80:

    print("High Confidence: Dog")
    
    elif prediction_probability >= 0.50:
    
    print("Low Confidence: Dog")
    
else:

    print("Classification: Cat")


    
🔄 2. Loop Control Statements

Loop control statements change the execution flow from its normal sequence.

🚫 break

Concept: Terminates the loop entirely and transfers execution to the statement immediately following the loop.

AI/ML Use Case: Early Stopping. If your model's loss stops decreasing or starts increasing (overfitting), you break the training loop early to save time and compute power.

Python:code

for epoch in range(1, 100):

    if loss < 0.001:
    
        print("Target accuracy reached. Stopping training.")
        
        break

        
⏭️ continue

Concept: Skips the rest of the current iteration and moves directly to the next iteration of the loop.

AI/ML Use Case: Skipping corrupted, missing (NaN), or invalid data points during data preprocessing.

Python : code


for image in dataset:

    if image.is_corrupted:
    
        continue  
        
    process_image(image)

    
🎛️ 3. Switch Statement (Match-Case)

Historically, Python did not have a traditional switch statement like C++ or Java. However, from Python 3.10+, structural pattern matching using the match and case keywords was introduced.

Concept: Compares a variable against multiple possible values (patterns) in a cleaner way than long if-elif-else chains.

AI/ML Use Case: Routing different evaluation metrics or selecting specific optimization algorithms based on user configuration.

Python:code

optimizer = "Adam"

match optimizer:

    case "SGD":
    
        print("Initializing Stochastic Gradient Descent")
        
    case "Adam":
    
        print("Initializing Adam Optimizer")
    case "RMSprop":
        print("Initializing RMSprop Optimizer")
    case _:
        print("Unknown optimizer. Defaulting to SGD.")  # '_' acts as the 'default' case


📔 AI/ML Diary - Day 4       
📌 Topics Covered

Introduction to Loops

The for Loop

The while Loop

Infinite Loops (while True)

Introduction to Functions

🔄 1. Loops in Python

Loops are used to execute a block of code repeatedly. In AI/ML, loops are fundamental for iterating through large datasets, processing images one by one, or running iterative training algorithms across multiple iterations (epochs).

🔹 The for Loop

Concept: Used for iterating over a sequence (like a list, tuple, dictionary, set, string, or a range of numbers). It runs a specific number of times.

AI/ML Use Case: Iterating through epochs to train a model, or looping over a list of files to load data.

Python

for epoch in range(1, 4):
   print(f"Training Epoch {epoch}...")
    
🔹 The while Loop

Concept: Executes a block of code as long as a specified condition remains True. It is used when the exact number of iterations is not known beforehand.

AI/ML Use Case: Training an agent in Reinforcement Learning until it reaches a specific goal or target score.

Python

loss = 0.5

while loss > 0.1:

    print(f"Current loss: {loss:.2f}. Optimizing model...")
    
       loss -= 0.15  
    
🔹 Infinite Loops (while True)

Concept: A loop that runs indefinitely because its conditional expression always evaluates to true. It is usually paired with a break statement to exit based on an internal trigger.

AI/ML Use Case: Setting up real-time computer vision or camera streams (e.g., OpenCV) where the script must process video frames continuously until the user presses a 'quit' key.

Python

while True:

    frame_status = check_camera_feed()
    
    if frame_status == "No Frame" or user_pressed_esc()
    
    print("Stopping video stream.")
        
        break 
        
    process_frame()
    

📔 AI/ML Diary - Day 5

📌 Topics Covered
Deep Dive into Functions

Functions with Arguments (Positional, Keyword, Default, *args, kwargs)

Recursion in Python

🧩 1. Deep Dive into Functions
Functions are self-contained modules of code that accomplish a specific task. They prevent code duplication and make machine learning pipelines cleaner, scalable, and easier to debug.

Python

def greet_developer():

    print("Ready to train models!")

greet_developer()


⚙️ 2. Functions with Arguments

Arguments are the actual data/values passed into a function when calling it. Python offers highly flexible ways to handle inputs, which is essential when configuring intricate ML model architectures.

🔹 Positional & Keyword Arguments

Positional: Arguments passed in the exact sequence defined by the function.

Keyword: Arguments passed explicitly using name=value pairs, ignoring the sequence.

Python

def configure_layer(neurons, activation):

    print(f"Layer created with {neurons} neurons and {activation} activation.")

configure_layer(64, "ReLU")               # Positional

configure_layer(activation="Sigmoid", neurons=32) # Keyword


🔹 Default Arguments

Allows parameters to have a default value if no argument is passed during the function call. This is exactly how popular ML libraries like Scikit-Learn handle hyperparameters (e.g., defaulting learning_rate or max_depth).

Python

def train_model(epochs=10):  # Default value is 10

    print(f"Training model for {epochs} epochs...")

train_model()    # Uses default (10)

train_model(50)  # Overrides default to 50

🔹 Arbitrary Arguments (*args and kwargs)

*args (Non-Keyword Arguments): Allows a function to accept any number of positional arguments as a tuple.

kwargs (Keyword Arguments): Allows a function to accept any number of keyworded arguments as a dictionary.

Python

# *args Use Case: Passing multiple feature arrays to process at once
def clean_features(*features):

    print(f"Processing datasets: {features}") 

# **kwargs Use Case: Dynamic hyperparameter configurations
def build_model(**hyperparameters):

    for param, value in hyperparameters.items():
    
        print(f"Setting {param} to {value}")

build_model(lr=0.01, batch_size=64, optimizer="Adam")


🔄 3. Recursion

Recursion is a programming technique where a function calls itself directly or indirectly to solve a smaller instance of the same problem.

Every recursive function requires:

Base Case: The condition that stops the recursion from running infinitely.

Recursive Case: The part where the function calls itself with a modified input.

🤖 AI/ML Relevance:

Recursion is heavily utilized in tree-based machine learning algorithms (like Decision Trees and Random Forests) to split nodes into child branches until a stopping criterion (base case) is reached.

Python

def factorial(n):

    if n == 1:  
    
        return 1
        
    else:
    
        return n * factorial(n - 1)

print(factorial(5))


📔 AI/ML Diary - Day 6

📌 Topics Covered

Introduction to File Handling

File Operations (Open, Read, Write, Close)

File Modes (r, w, a, r+)

The with Statement (Context Manager)

Relevance in AI/ML

📂 1. Introduction to File Handling

File handling is a crucial concept in programming that allows us to create, read, update, and delete files stored on the local disk.

In AI/ML, data rarely lives directly inside your code script. Instead, it is stored externally in formats like .txt, .csv, .json, or .xlsx. Learning how to stream and manipulate these files is the first step toward building actual data pipelines.

⚙️ 2. Basic File Operations & Modes
Python has a built-in open() function to interact with files. It requires two main parameters: the File Name and the Mode.

🛠️ Common File Modes:

'r' (Read): Default mode. Opens a file for reading; raises an error if the file does not exist.

'w' (Write): Opens a file for writing. Creates a new file if it doesn't exist, or truncates (overwrites) the file if it does.

'a' (Append): Opens a file to add data to the end of it without erasing existing content.

'rb' / 'wb' (Binary Modes): Used for non-text files like images, videos, or serialized ML models.

🚫 The Traditional Approach (Manual Close):

When you open a file manually, you must close it using .close() to free up system memory resources.

Python

file = open("dataset.txt", "r")

content = file.read()

print(content)

file.close()  


🔒 3. The Modern Approach: Using with Keyword

The standard best practice in Python is using the with statement (also known as a Context Manager).

Why use it?: It automatically closes the file as soon as the nested code block completes execution, even if an unexpected error or crash occurs midway.

Python


with open("training_logs.txt", "w") as file:

    file.write("Epoch 1: Loss = 0.045\n")
    
    file.write("Epoch 2: Loss = 0.012\n")


with open("training_logs.txt", "r") as file:

    lines = file.readlines() 
    
    for line in lines:
    
        print(line.strip())
        
🤖 4. Practical Relevance in AI/ML

File handling forms the foundation for data ingestion and model persistence:

Loading Raw Data: Parsing unstructured .txt text files for Natural Language Processing (NLP) or loading flat config metrics.

Saving Logs: Recording loss, accuracy values, and timestamp details during long training sessions so you can inspect them later.

Model Serialization (Pickling): Saving your trained algorithm weights into a binary file (.pkl or .h5) onto the disk so it can be deployed to production later without retraining.



📔 AI/ML Diary - Day 7

📌 Topics Covered

Introduction to Errors vs. Exceptions

The try-except Block

Handling Multiple Exceptions

The else and finally Blocks

Raising Custom Exceptions (raise)

Relevance in AI/ML

⚠️ 1. Errors vs. Exceptions

Syntax Errors: Mistakes in the code structure that prevent Python from compiling/running it (e.g., forgetting a colon : or bad indentation).

Exceptions: Errors detected during execution (runtime). The syntax is correct, but an operation fails (e.g., dividing by zero or trying to load a file that doesn't exist).

If an exception is not handled, the program crashes instantly. In production AI pipelines, we use Exception Handling to keep the application running smoothly even when errors occur.

🛠️ 2. The Core Exception Blocks (try, except, else, finally)

Python handles exceptions using a structured block layout:

Python

try:

    
    result = 10 / 0
    
except ZeroDivisionError as e:

    print(f"Error caught: {e}")
    
else:
    
    print("Everything ran successfully!")
    
finally:

    print("Cleanup operations complete.")

    
🗂️ 3. Handling Multiple Exceptions

A single block of code can throw different types of exceptions. You can catch them specifically to handle each scenario cleanly.

Python

try:

    with open("dataset.csv", "r") as file:
    
        data = file.read()
        
    value = data[10] / 0  # Might trigger IndexError or ZeroDivisionError
    

except FileNotFoundError:

    print("The requested data file is missing!")
    
except ZeroDivisionError:

    print("Cannot compute metrics; division by zero encountered.")
    
except Exception as e:
    
    print(f"An unexpected error occurred: {e}")

    
🚀 4. Raising Exceptions (raise)

You can force an exception to occur manually using the raise keyword if specific business logic constraints are violated.

Python

def check_batch_size(batch_size):

    if batch_size <= 0:
    
        raise ValueError("Batch size must be a positive integer greater than 0!")
        
    print(f"Batch size configured to {batch_size}")

check_batch_size(-5) 


🤖 5. Practical Relevance in AI/ML

Exception handling is vital for building resilient automation and data science loops:

Robust Data Ingestion: If you are scraping thousands of images or text files from the web and one link is broken (URLError / HTTPError), an exception handler allows your script to skip that file and continue downloading the rest without crashing.

Dynamic System Checkpoints: Ensuring user inputs match model expectations (e.g., throwing an error if a user submits text data to a model that only takes image arrays).

API Deployment: When serving a model using frameworks like Flask or FastAPI, exception blocks ensure that invalid incoming user requests return a clean 400 Bad Request error message instead of crashing the entire backend server.



📔 AI/ML Diary - Day 8

📌 Topics Covered

Introduction to Object-Oriented Programming (OOP) in Python

What is Inheritance?

Types of Inheritance (Single, Multiple, Multilevel, Hierarchical, Hybrid)

Relevance in AI/ML

🏗️ 1. What is Inheritance?

Inheritance is a core pillar of OOP that allows a Child class (Derived class) to adopt attributes and methods from a Parent class (Base class). This promotes code reusability and helps build organized, scalable software architectures.

🌿 2. Types of Inheritance in Python

🔹 1. Single Inheritance

A child class inherits from only one parent class.

AI/ML Use Case: Creating a specific baseline Neural Network layer from a generic layer template.

Python

class Model: 

    def train(self): print("Training...")

class LinearRegression(Model): 

    def predict(self): print("Predicting...")

    
🔹 2. Multiple Inheritance

A child class inherits features from more than one parent class.

AI/ML Use Case: Combining separate independent utilities, like an image data preprocessor and an evaluation logger, into a single trainer pipeline.

Python

class DataPreprocessor: def clean(self): print("Cleaning data...")

class Logger: def log(self): print("Logging metrics...")

class TrainingPipeline(DataPreprocessor, Logger):
    pass

    
🔹 3. Multilevel Inheritance

A child class inherits from a parent class, which itself is a child of another parent class (forming a chain).

Python

class Component: def initialize(self): print("Hardware Init")

class GPU(Component): def allocate_mem(self): print("VRAM allocated")

class CudaCore(GPU): def compute(self): print("Parallel processing execution")


🔹 4. Hierarchical Inheritance

Multiple child classes inherit from one single parent class.

AI/ML Use Case: This is exactly how popular frameworks like PyTorch or Scikit-Learn structure their algorithms. A base model class branches out into specific architectures.

Python

class Classifier: 

    def evaluate(self): print("Calculating Accuracy...")

class SVM(Classifier): pass       

class RandomForest(Classifier): pass 


🔹 5. Hybrid Inheritance

A blend of two or more types of inheritance mentioned above. It often forms a diamond shape structure, which Python resolves smoothly using the MRO (Method Resolution Order) protocol.

🤖 3. Practical Relevance in AI/ML

If you open the source code of library tools like PyTorch (torch.nn.Module) or Scikit-Learn (BaseEstimator), you will see that everything relies heavily on inheritance:

Custom Deep Learning Layers: When building a custom neural network layer in PyTorch, your custom class must inherit from nn.Module. This lets your class automatically use heavy background tools like .to('cuda'), parameters tracking, and backpropagation mechanics without you having to code them from scratch.

Custom Scikit-Learn Transformers: By inheriting from BaseEstimator and TransformerMixin, your custom text/image cleaner can plug cleanly directly into a standard Pipeline object.




📔 AI/ML Diary - Day 9📌

Topics Covered

Constructors (__init__)

EncapsulationAccess Specifiers (Public, Protected, Private)

Relevance in AI/ML

🏗️ 1. Constructors (__init__)A constructor is a special method called automatically when an object of a class is instantiated. In Python, the __init__ method acts as the constructor. Its main purpose is to initialize the attributes (variables) of the class.

🤖 AI/ML Practical Use Case:Initializing model hyperparameters when creating a model object.

Python

class LogisticRegression:

    def __init__(self, learning_rate=0.01, iterations=1000):
    
        self.lr = learning_rate          # Initializing hyperparameter
        
        self.iters = iterations        # Initializing hyperparameter
        
        self.weights = None             # Initializing model weights placeholder

model = LogisticRegression(learning_rate=0.05)


🔒 2. EncapsulationEncapsulation is the practice of bundling data (attributes) and methods that operate on that data into a single unit (a class), while restricting direct access to some of the object's components. This prevents accidental data modification.Instead of modifying data directly, we use public methods like Getters (to view data) and Setters (to safely update data).


🚦 3. Access SpecifiersPython doesn't have strict enforcement keywords like public, private, or protected (like Java or C++). Instead, it relies on naming conventions to define the accessibility of data:Specifier TypeConventionDescriptionPublicnameAccessible from anywhere inside or outside the class.Protected_nameOne underscore. Suggests it should only be accessed within the class and its sub-classes.Private__name__Two underscores. Triggers Name Mangling; cannot be accessed directly outside the class.🛠️ Code Implementation:Pythonclass NeuralNetwork:


    def __init__(self):
    
        self.architecture = "CNN" # Public: Anyone can see/change this
        
        self._learning_rate = 0.01      # Protected: Sub-classes should use this
        
        self.__weights = [0.1, -0.2]    # Private: Crucial internal data; protected from direct outside changes

nn = NeuralNetwork()

print(nn.architecture)     

print(nn._learning_rate)  



🤖 4. Practical Relevance in AI/MLEncapsulation and access specifiers are key to protecting internal algorithm mechanics:Protecting Trained Weights: In frameworks like Scikit-Learn or PyTorch, internal parameters like raw optimization weights or calculated gradients are kept private or protected. This stops an external script from accidentally rewriting the model's brain mid-validation.Exposing API Pipelines: You isolate the complex mathematics inside private methods (__calculate_gradients()) and only expose clean public methods (.fit() and .predict()) to the final user.



📔 AI/ML Diary - Day 10
📌 Topics Covered
Polymorphism

Method Overloading vs. Method Overriding

Abstraction

The super() Function

Relevance in AI/ML

🎭 1. Polymorphism

Polymorphism literally means "many forms." In OOP, it allows different classes to implement methods with the same name, enabling a single interface to handle various underlying data types or model architectures.

🔹 Method Overloading

Concept: Having multiple methods with the same name but different parameter signatures in the same class.

In Python: Python does not natively support traditional method overloading. If you define a method twice, the latest definition overwrites the previous one. However, we achieve similar functionality using default arguments or *args.

Python

class Predictor:
    
    def predict(self, data=None):
    
        if data is None:
        
            return "No data provided"
            
        return f"Predicting on {len(data)} samples"

        
🔹 Method Overriding

Concept: Occurs when a Child class provides a specific implementation for a method that is already defined in its Parent class.

AI/ML Use Case: Overriding generic model behavior to create custom model execution loops.

Python

class BaseEstimator:

    def fit(self):
    
        print("Generic fit routine")

class DecisionTree(BaseEstimator):

    def fit(self): 
    
        print("Building decision tree nodes based on Information Gain...")


        
🏛️ 2. Abstraction

Abstraction is the concept of hiding complex internal implementation details and exposing only the essential interface to the user.

In Python, abstraction is enforced using the abc (Abstract Base Class) module and the @abstractmethod decorator. An abstract class cannot be instantiated directly; any child class inheriting from it must implement all abstract methods.

Python

from abc import ABC, abstractmethod

class BaseMLModel(ABC):

    @abstractmethod
    
    def train(self, X, y):
    
        pass 

class KNN(BaseMLModel):

    def train(self, X, y):
    
        print("Storing dataset points for distance computation...")
        
🦸 3. The super() Function

The super() function is used to call methods or constructors from a parent class inside a child class. It prevents redundant code and allows the child class to extend parent behavior cleanly.

Python

class NeuralNetwork:

    def __init__(self, layers):
    
        self.layers = layers

class ConvolutionalNet(NeuralNetwork):

    def __init__(self, layers, kernel_size):
    
        super().__init__(layers)  
        
        self.kernel_size = kernel_size
        
🤖 4. Practical Relevance in AI/ML:-
Uniform ML Pipelines (Polymorphism): Scikit-Learn uses polymorphism extensively. Because every model (Linear Regression, SVM, Random Forest) implements standard .fit() and .predict() methods, you can plug any model seamlessly into a shared evaluation loop without changing your code structure.

Framework Standardization (Abstraction): PyTorch uses abstract classes for torch.utils.data.Dataset. When creating a custom dataset, you must override __len__() and __getitem__() so PyTorch's DataLoader knows how to batch your data.

Layer Initialization (super()): Every custom deep learning model inheriting from torch.nn.Module starts its __init__ method with super().__init__() to initialize PyTorch's underlying computational graph tracking.



📔 AI/ML Diary - Day 11

📌 Topics Covered
Introduction to SQL & Data Definition Language (DDL)

Key DDL Commands (CREATE, ALTER, DROP, TRUNCATE, RENAME)

SQL Constraints (PRIMARY KEY, FOREIGN KEY, NOT NULL, UNIQUE, CHECK)

Relevance of DDL in AI/ML Data Engineering

🗄️ 1. What is SQL & DDL?

Structured Query Language (SQL) is the standard language for managing relational databases.

Data Definition Language (DDL) is a sub-category of SQL commands used to define, modify, and manage database structures (like tables, schemas, and indexes) rather than manipulating the actual data records inside them.

Key Rule: DDL commands are auto-committed, meaning changes made to the database structure are saved permanently and cannot be rolled back.

🛠️ 2. Core DDL Commands

🔹 1. CREATE
Used to create a new database object (like a table) with specified columns, data types, and constraints.

SQL
CREATE TABLE ml_features (
    feature_id INT PRIMARY KEY,
    feature_name VARCHAR(50) NOT NULL,
    importance_score FLOAT DEFAULT 0.0,
    created_at TIMESTAMP
);

🔹 2. ALTER

Used to modify an existing table structure (adding, modifying, or dropping columns).

SQL
-- Adding a new column to store normalized values
ALTER TABLE ml_features ADD COLUMN is_normalized BOOLEAN;

-- Modifying column data type
ALTER TABLE ml_features MODIFY COLUMN feature_name VARCHAR(100);

🔹 3. TRUNCATE

Removes all rows from a table instantly while keeping the table structure intact for future data loading. Fast and efficient for resetting datasets.

SQL
TRUNCATE TABLE ml_features;

🔹 4. DROP

Deletes the table entirely along with its schema and structure from the database.

SQL
DROP TABLE ml_features;

🔹 5. RENAME

Renames an existing table or database object.

SQL
RENAME TABLE ml_features TO model_features;

🔒 3. SQL Constraints
Constraints enforce data integrity rules on table columns during table creation:

PRIMARY KEY: Uniquely identifies each record in a table (cannot be NULL).

FOREIGN KEY: Links a record in one table to the primary key of another table, ensuring relational consistency.

NOT NULL: Ensures that a column cannot store NULL (missing) values.

UNIQUE: Ensures that all values in a column are distinct.

CHECK: Validates that values in a column meet a specific mathematical or logical condition.

SQL
CREATE TABLE dataset_metadata (
    dataset_id INT PRIMARY KEY,
    dataset_name VARCHAR(50) UNIQUE NOT NULL,
    sample_count INT CHECK (sample_count > 0)
);
🤖 4. Practical Relevance in AI/ML
Real-world AI/ML applications rely heavily on robust data engineering before any training happens:

Feature Stores: ML teams build SQL schemas using DDL to define structured Feature Stores (centralized repositories for engineered features) so different models can read from standardized schemas.

Data Pipeline Ingestion: Before dumping raw training data from pandas dataframes into enterprise data warehouses (like Snowflake, PostgreSQL, or BigQuery), DDL commands set up strictly typed destination tables to prevent data type mismatches.

Data Quality Enforcers: Constraints like CHECK and NOT NULL act as the first line of defense during data collection, preventing bad or empty inputs from corrupting training datasets.


📔 AI/ML Diary - Day 12

📌 Topics Covered
Introduction to Data Manipulation Language (DML)

Key DML Commands (SELECT, INSERT, UPDATE, DELETE)

Filtering and Sorting (WHERE, ORDER BY, LIMIT)

Relevance of DML in Data Preprocessing for AI/ML

🗃️ 1. What is Data Manipulation Language (DML)?

While DDL (Data Definition Language) focuses on creating and modifying the database structure, DML (Data Manipulation Language) deals with querying, inserting, modifying, and removing the actual records stored within those tables.

Key Rule: Unlike DDL commands, DML actions are not auto-committed by default in transactional databases (they can be saved using COMMIT or rolled back using ROLLBACK).

🛠️ 2. Core DML Commands

🔹 1. INSERT

Used to add new data rows/records into an existing table.

SQL
-- Inserting a single record into a dataset table
INSERT INTO customer_churn (customer_id, age, monthly_charges, churned)
VALUES (101, 34, 79.50, 'No');

-- Inserting multiple records at once
INSERT INTO customer_churn (customer_id, age, monthly_charges, churned)
VALUES 
    (102, 45, 110.20, 'Yes'),
    (103, 29, 45.00, 'No');
    
🔹 2. SELECT

Used to fetch/query records from a table. This is the primary command used for extracting datasets for ML modeling.

SQL
-- Fetching all columns
SELECT * FROM customer_churn;

-- Fetching specific features/columns
SELECT customer_id, monthly_charges FROM customer_churn;

🔹 3. UPDATE

Used to modify existing values inside specific rows in a table.

SQL
-- Imputing or updating missing values
UPDATE customer_churn 
SET monthly_charges = 50.00 
WHERE customer_id = 101;

🔹 4. DELETE

Used to remove specific rows from a table based on a condition.

SQL
-- Removing corrupt or irrelevant outlier records
DELETE FROM customer_churn 
WHERE age < 18 OR age > 100;

🔍 3. Filtering & Query Control

To extract precise subsets of data for training, DML commands rely on clause controls:

WHERE: Filters rows before pulling or modifying data based on logical conditions.

ORDER BY: Sorts the resulting records in ascending (ASC) or descending (DESC) order.

LIMIT: Restricts the number of returned rows (useful for inspecting large datasets).

SQL
-- Fetching top 5 high-value customers for targeting model
SELECT customer_id, monthly_charges 
FROM customer_churn 
WHERE churned = 'No' AND monthly_charges > 80.00
ORDER BY monthly_charges DESC
LIMIT 5;

🤖 4. Practical Relevance in AI/ML

DML is the main bridge between relational databases and Data Science toolkits (Pandas, PySpark):

Dataset Extraction: Data Scientists use SQL SELECT statements inside Python (using SQLalchemy, Connector/Python, or pd.read_sql()) to query production databases directly into pandas DataFrames.

Data Cleaning at Source: Filtering out bad records (DELETE or WHERE clauses) directly inside SQL is computationally faster than pulling gigabytes of uncleaned data into memory and cleaning it in Python.

Saving Model Inferences: After running predictions, results (like churn likelihood or sentiment scores) are written back into database tables using INSERT or UPDATE commands for downstream visualization tools (Tableau, PowerBI).


📔 AI/ML Diary - Day 13

📌 Topics Covered
Introduction to SQL Functions

Aggregate Functions (COUNT, SUM, AVG, MIN, MAX)

Scalar / Single-Row Functions (String, Numeric, Date Functions)

Grouping & Filtering Aggregated Data (GROUP BY, HAVING)

Relevance in Exploratory Data Analysis (EDA)


⚙️ 1. What are SQL Functions?

SQL functions are built-in operations that take inputs, perform computations, and return a result. They are crucial for summarizing raw data, performing mathematical transformations, and cleaning text directly inside the database before exporting it for machine learning pipelines.

SQL functions are broadly divided into two categories:

Aggregate Functions: Perform calculations on multiple rows and return a single summary value.

Scalar Functions: Perform operations on individual values and return a result for every row.

📊 2. Aggregate Functions

Aggregate functions are the backbone of database-level statistical summaries.

Function  Description

Example SQL Query

COUNT()  : Counts the number of rows or non-null values.

SELECT COUNT(customer_id) FROM users;

SUM()Calculates the total sum of a numeric column.

SELECT SUM(total_spend) FROM transactions;

AVG()Computes the arithmetic mean of a column.

SELECT AVG(age) FROM churn_dataset;

MIN()Finds the minimum value in a feature column.

SELECT MIN(income) FROM applicants;

MAX()Finds the maximum value in a feature column.

SELECT MAX(credit_score) FROM applicants;


3. Scalar Functions
   
Scalar functions operate on individual data cells to clean or reformat data points row by row.

🔹 String Functions (Data Cleaning)
UPPER() / LOWER(): Standardizes case for text processing. LOWER(city)

TRIM(): Removes leading and trailing whitespaces from strings.

CONCAT(): Combines multiple columns into a single string. CONCAT(first_name, ' ', last_name)

LENGTH(): Returns the character length of a text string (useful for NLP text-length features).

Numeric Functions (Feature Engineering)

ROUND(col, decimals): Rounds a numeric value to specified decimal places. ROUND(AVG(price), 2)

ABS(): Returns the absolute (positive) value of a number.

POWER(x, y) / SQRT(x): Performs exponential or square root calculations.

🔹 Date & Time Functions

NOW() / CURRENT_DATE(): Fetches the current timestamp.

DATEDIFF() / EXTRACT(): Calculates age or extracts specific components (Year, Month, Day) from dates.

4. Grouping & Filtering Aggregated Data (GROUP BY & HAVING)
5. 
To analyze stats across different categories (e.g., average salary per department), we pair aggregate functions with the GROUP BY clause.

GROUP BY: Groups rows that have the same values into summary rows.

HAVING: Filters aggregated groups after GROUP BY is applied (Note: WHERE filters individual rows before aggregation).

SQL
-- Calculating average purchase value per customer segment
-- Filtering segments where the average purchase exceeds $100
SELECT 
    customer_segment, 
    COUNT(customer_id) AS total_customers,
    ROUND(AVG(purchase_amount), 2) AS avg_spend
FROM sales_data
WHERE status = 'Completed' -- Filters individual rows
GROUP BY customer_segment
HAVING AVG(purchase_amount) > 100.00; -- Filters grouped stats

5. Practical Relevance in AI/ML
6. 
SQL functions streamline early-stage Exploratory Data Analysis (EDA) and Feature Engineering:

Statistical Summaries (EDA): Using AVG(), MIN(), MAX(), and COUNT() helps Data Scientists instantly spot distributions, class imbalances, and data ranges without loading raw data into Python memory.

Category Aggregation: Computing aggregate metrics per user (e.g., SUM(total_orders), AVG(session_time)) allows you to engineer rich behavioral features from raw event log tables.

Data Standardization: Cleaning messy user inputs with TRIM() or LOWER() at the database level saves execution time during NLP preprocessing.
