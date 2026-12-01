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



Day 14: Advanced SQL – Joins & Subqueries

Topics Covered: INNER JOIN, LEFT JOIN, RIGHT JOIN, FULL OUTER JOIN, Subqueries, Common Table Expressions (CTEs).

Core Theory: Relational databases split data across normalized tables to avoid redundancy. Joins combine rows from two or more tables based on a related column (usually a Primary Key and Foreign Key). CTEs (WITH clause) break down complex nested queries into readable blocks.

AI/ML Relevance: Real-world training datasets are rarely stored in a single table. Joins merge user demographics, transaction logs, and product metadata into one unified feature table before model training.



Day 15: Python Data Science Setup & Introduction to NumPy

Topics Covered: Jupyter Notebooks/VS Code, Anaconda/Virtual Environments, NumPy Arrays (ndarray), Array Attributes (shape, ndim, dtype).

Core Theory: NumPy (Numerical Python) provides high-performance multidimensional array objects. Unlike Python lists, NumPy arrays store homogeneous data types in contiguous memory blocks, enabling fast vectorized mathematical operations without explicit for loops.

AI/ML Relevance: Images, audio signals, and tabular datasets are all converted into numerical tensors/arrays under the hood before being fed into ML algorithms.



Day 16: NumPy Array Operations, Indexing & Broadcasting

Topics Covered: Slicing, Boolean Indexing, Mathematical/Statistical Methods (mean, std, dot), Broadcasting, Reshaping (reshape, flatten).

Core Theory: Broadcasting allows NumPy to perform arithmetic operations on arrays of different shapes by automatically stretching the smaller array across the larger one. Matrix multiplication (np.dot or @) forms the computational core of linear models and neural networks.

AI/ML Relevance: Reshaping image arrays (e.g., from (28, 28) to (784, 1)) and normalizing pixel values across entire batches in milliseconds.



Day 17: Introduction to Pandas – Series & DataFrames

Topics Covered: Pandas Series, DataFrame, Reading/Writing files (read_csv, read_excel, read_sql), Basic Inspection (head, info, describe).

Core Theory: Pandas is built on top of NumPy and introduces labeled axes. A Series is a 1D labeled array, while a DataFrame is a 2D labeled tabular structure with rows and columns of potentially different data types.

AI/ML Relevance: Pandas is the primary workspace for loading, inspecting, and manipulating structured tabular datasets during Exploratory Data Analysis (EDA).



Day 18: Data Cleaning & Preprocessing with Pandas

Topics Covered: Handling Missing Values (isnull, dropna, fillna), Removing Duplicates (drop_duplicates), String Operations (.str), Data Type Conversion (astype).

Core Theory: Real-world data is typically messy and incomplete. Missing values (NaN) can either be dropped (if sparse) or imputed using statistical measures like mean, median, or mode to preserve dataset size.

AI/ML Relevance: Most machine learning algorithms (such as Scikit-Learn's linear models and SVMs) will throw errors if fed NaN values or unformatted string types.Day 19: Pandas Aggregation, Merging & Time-Series BasicsTopics Covered: groupby(), agg(), pivot_table(), merge(), concat(), pd.to_datetime().

Core Theory: Similar to SQL, groupby() splits data into groups based on criteria, applies a function independently, and combines the results. merge() performs database-style joins directly in Python memory.


AI/ML Relevance: Engineering aggregated historical features (e.g., calculating a user's 30-day rolling average spend) and extracting cyclical time features (day of week, month, hour).


Day 20: Data Visualization – MatplotlibTopics Covered: Pyplot API, Line Plots, Bar Charts, Scatter Plots, Histograms, Subplots, Customizing Labels & Legends.

Core Theory: Matplotlib is the foundational plotting library in Python. Line plots show trends over time, histograms reveal frequency distributions of single variables, and scatter plots highlight relationships between two continuous variables.

AI/ML Relevance: Plotting training vs. validation loss curves over epochs to diagnose underfitting or overfitting visually.




Day 21: Statistical Data Visualization – Seaborn

Topics Covered: Distribution Plots (histplot, kdeplot), Categorical Plots (boxplot, violinplot), Relational Plots (pairplot), Correlation Heatmaps (heatmap).


Core Theory: Built on Matplotlib, Seaborn integrates tightly with Pandas DataFrames and provides high-level statistical graphics. Boxplots identify outliers using quartiles, while heatmaps visualize correlation matrices.

AI/ML Relevance: Detecting multicollinearity (highly correlated features) via heatmaps and identifying target class distributions before selecting a model.


Day 22: Descriptive Statistics & Probability Foundations

Topics Covered: Central Tendency (Mean, Median, Mode), Dispersion (Variance, Standard Deviation, IQR), Skewness, Kurtosis, Normal (Gaussian) Distribution.

Core Theory: Descriptive statistics summarize dataset properties. Standard deviation measures how spread out numbers are from the mean. Many statistical tests and ML models assume features follow a bell-shaped Normal Distribution.

AI/ML Relevance: Understanding data spread helps choose the right imputation method (median for skewed data, mean for normal data) and scaling strategy.



Day 23: Inferential Statistics & Hypothesis Testing


Topics Covered: Population vs. Sample, Central Limit Theorem, Hypothesis Testing (Null $H_0$ vs. Alternative $H_1$), p-value, Confidence Intervals, Z-test & T-test, Chi-Square Test.


Core Theory: Inferential statistics allows making predictions about a large population based on a sample. A low p-value (typically less than 0.05) indicates strong evidence against the null hypothesis, suggesting an observed effect is statistically significant.

AI/ML Relevance: Performing A/B testing to evaluate if a newly deployed ML model genuinely improves business metrics over the old model, and selecting statistically significant features.



Day 24: Feature Engineering & Feature Scaling

Topics Covered: Encoding Categorical Data (One-Hot Encoding, Label Encoding, Ordinal Encoding), Feature Scaling (StandardScaler, MinMaxScaler, RobustScaler).


Core Theory: Algorithms require numerical inputs. Categorical text is converted into binary indicator columns (One-Hot) or integer ranks (Ordinal). Scaling brings all numerical features onto a similar scale so large-magnitude features do not dominate smaller ones.

AI/ML Relevance: Essential for distance-based algorithms (KNN, K-Means, SVM) and gradient-descent-based models (Linear/Logistic Regression, Neural Networks).




Day 25: Introduction to Machine Learning & Scikit-Learn Workflow


Topics Covered: Supervised vs. Unsupervised vs. Reinforcement Learning, Train-Test Split, Data Leakage, Scikit-Learn Estimator API (fit, transform, predict).


Core Theory: Machine learning learns patterns from historical data to generalize to unseen data. Splitting data into training and testing sets prevents evaluating a model on data it has already memorized.

AI/ML Relevance: Establishing a clean, leak-free modeling pipeline where scalers and encoders are fit only on training data before transforming test data.




Day 26: Simple & Multiple Linear Regression

Topics Covered: Ordinary Least Squares (OLS), Cost Function (Mean Squared Error), Gradient Descent, Assumptions of Linear Regression, Evaluation Metrics ($R^2$, Adjusted $R^2$, MAE, RMSE).


Core Theory: Linear regression models a continuous target variable $y$ as a linear combination of input features $X$ ($y = wX + b$). Gradient Descent iteratively adjusts weights $w$ and bias $b$ to minimize the MSE loss function.

AI/ML Relevance: Used for continuous forecasting tasks such as predicting house prices, sales revenue, or temperature.




Day 27: Regularization – Ridge, Lasso & ElasticNet

Topics Covered: Bias-Variance Tradeoff, Overfitting vs. Underfitting, L1 Regularization (Lasso), L2 Regularization (Ridge), ElasticNet.


Core Theory: Overfitting happens when a model captures noise instead of the underlying pattern. Regularization adds a penalty term to the loss function to keep model weights small. L1 (Lasso) can shrink irrelevant feature weights to zero, performing automatic feature selection.

AI/ML Relevance: Controlling model complexity in high-dimensional datasets where features outnumber observations or exhibit multicollinearity.




Day 28: Logistic Regression (Binary & Multiclass Classification)


Topics Covered: Sigmoid Function, Log-Loss (Binary Cross-Entropy), Decision Boundary, Odds Ratio, Softmax Regression for Multiclass.

Core Theory: Despite its name, Logistic Regression is a classification algorithm. It passes a linear equation through a Sigmoid function to squash outputs into probabilities between 0 and 1, classifying instances based on a threshold (usually 0.5).


AI/ML Relevance: Widely used as a fast, interpretable baseline for binary classification problems like spam detection, credit default prediction, and medical diagnosis.




Day 29: Classification Evaluation Metrics

Topics Covered: Confusion Matrix (TP, TN, FP, FN), Accuracy, Precision, Recall (Sensitivity), F1-Score, ROC Curve & AUC Score.

Core Theory: Accuracy alone can be misleading on imbalanced datasets (e.g., 99% non-fraud, 1% fraud). Precision measures how many predicted positives were actually positive, while Recall measures how many actual positives the model caught.


AI/ML Relevance: Selecting the right optimization metric based on business risk (e.g., maximizing Recall in cancer screening to minimize false negatives).




Day 30: K-Nearest Neighbors (KNN) & Naive Bayes


Topics Covered: Euclidean/Manhattan Distance, Choosing optimal $K$, Bayes' Theorem, Conditional Independence, Gaussian & Multinomial Naive Bayes.


Core Theory: KNN is a non-parametric, lazy-learning algorithm that classifies a point based on the majority vote of its $K$ closest neighbors. Naive Bayes applies Bayes' theorem assuming features are independent given the class label.

AI/ML Relevance: KNN works well for small-scale recommendation systems, while Multinomial Naive Bayes is a classic, ultra-fast baseline for text classification and sentiment analysis.




Day 31: Decision Trees (CART)


Topics Covered: Root/Internal/Leaf Nodes, Impurity Measures (Gini Impurity, Entropy & Information Gain), Tree Pruning (max_depth, min_samples_split).

Core Theory: Decision Trees recursively split data into subsets based on feature thresholds that maximize purity (Information Gain). Unconstrained trees tend to overfit by growing deep enough to memorize every training point.

AI/ML Relevance: Highly interpretable white-box models capable of capturing non-linear relationships without requiring feature scaling.




Day 32: Support Vector Machines (SVM)

Topics Covered: Hyperplanes, Maximum Margin Classifier, Support Vectors, Hard vs. Soft Margin (C parameter), The Kernel Trick (RBF, Polynomial).


Core Theory: SVM finds the optimal hyperplane that maximizes the margin between classes. When data is not linearly separable, the Kernel Trick projects data into a higher-dimensional space where a linear separator can be found.


AI/ML Relevance: Effective in high-dimensional spaces such as image recognition and bioinformatics gene classification.





Day 33: Ensemble Learning – Bagging & Random Forest


Topics Covered: Wisdom of the Crowd, Bootstrap Aggregating (Bagging), Out-of-Bag (OOB) Error, Random Forest Classifier/Regressor, Feature Importance.


Core Theory: Bagging trains multiple high-variance models (typically deep Decision Trees) independently on random subsets of data with replacement and averages their predictions. Random Forest adds further randomness by considering only a random subset of features at each split.


AI/ML Relevance: One of the most reliable, out-of-the-box algorithms for structured tabular data, significantly reducing overfitting compared to single decision trees.




Day 34: Ensemble Learning – Boosting (AdaBoost, Gradient Boosting, XGBoost)


Topics Covered: Sequential Learning, AdaBoost, Gradient Boosted Decision Trees (GBDT), XGBoost / LightGBM architecture basics.

Core Theory: Unlike Bagging (parallel), Boosting builds trees sequentially, where each new tree focuses on correcting the residual errors made by the previous trees. XGBoost optimizes this with regularization, parallel tree construction, and built-in missing-value handling.

AI/ML Relevance: Dominates competitive machine learning (like Kaggle) and industry tabular prediction tasks due to high predictive accuracy.




Day 35: Cross-Validation & Hyperparameter 


topics Covered: K-Fold Cross-Validation, Stratified K-Fold, GridSearchCV, RandomizedSearchCV, Scikit-Learn Pipeline.Core Theory: A single train-test split can produce noisy performance estimates. K-Fold splits data into $K$ subsets, training and validating $K$ times so every data point gets evaluated. Tuning searches for the best hyperparameter combinations systematically.


AI/ML Relevance: Wrapping preprocessing and modeling into a Pipeline alongside GridSearchCV ensures reproducible, production-grade model selection.




Day 36: Unsupervised Learning – Clustering (K-Means & Hierarchical)


Topics Covered: Centroids, Inertia (Within-Cluster Sum of Squares), Elbow Method, Silhouette Score, Agglomerative Hierarchical Clustering, Dendrograms, DBSCAN.


Core Theory: Clustering groups unlabeled data points based on similarity. K-Means iteratively assigns points to the nearest centroid and updates centroid positions until convergence. DBSCAN groups dense regions and identifies outliers as noise.


AI/ML Relevance: Customer segmentation, anomaly detection in network traffic, and grouping similar documents or images without manual labels.





Day 37: Dimensionality Reduction – PCA


Topics Covered: Curse of Dimensionality, Covariance Matrix, Eigenvalues & Eigenvectors, Principal Component Analysis (PCA), Explained Variance Ratio.


Core Theory: High-dimensional datasets increase computation time and risk overfitting. PCA transforms correlated features into a smaller set of uncorrelated variables called Principal Components, ordered by the amount of variance they capture from the original data.


AI/ML Relevance: Compressing high-dimensional datasets, speeding up training pipelines, and projecting multi-dimensional data down to 2D or 3D for visualization.





Day 38: Introduction to Deep Learning & Artificial Neural Networks (ANN)


Topics Covered: Biological vs. Artificial Neuron, Perceptron, Weights, Bias, Activation Functions (ReLU, Sigmoid, Tanh, Softmax), Multi-Layer Perceptron (MLP).


Core Theory: An ANN consists of input, hidden, and output layers of interconnected nodes. Non-linear activation functions (especially ReLU) allow neural networks to learn complex, non-linear mappings rather than collapsing into a single linear transformation.


AI/ML Relevance: Forms the foundational architecture for modern Deep Learning across vision, language, and audio domains.





Day 39: Training Neural Networks – Forward & Backpropagation


Topics Covered: Forward Pass, Loss Functions, Chain Rule of Calculus, Backpropagation, Optimizers (SGD, Momentum, RMSprop, Adam), Epochs & Batch Size.


Core Theory: During the forward pass, inputs flow through layers to generate a prediction and compute loss. Backpropagation uses the chain rule to compute gradients of the loss with respect to every weight, and optimizers like Adam update weights to minimize error.


AI/ML Relevance: Understanding gradient flow helps diagnose training issues like vanishing/exploding gradients and tune learning rates effectively.




Day 40: Regularization & Optimization in Deep Learning


Topics Covered: Dropout Layers, Batch Normalization, Early Stopping, Weight Initialization (Xavier/He), Vanishing Gradient Problem.


Core Theory: Neural networks have millions of parameters and easily overfit. Dropout randomly deactivates a fraction of neurons during each training step, forcing the network to learn redundant representations. Batch Normalization stabilizes and accelerates training by normalizing layer inputs.


AI/ML Relevance: Standard techniques required to train deep architectures reliably without overfitting or stalling.





Day 41: Computer Vision Basics – Convolutional Neural Networks (CNN)


Topics Covered: Image Tensors, Convolutional Layers, Filters/Kernels, Stride & Padding, Pooling Layers (Max Pooling), Flattening, Transfer Learning concept.


Core Theory: Instead of flattening images and losing spatial context, CNNs slide small learnable filters across images to detect local patterns (edges, textures, shapes). Pooling layers downsample feature maps to reduce computation and add spatial invariance.


AI/ML Relevance: Powers medical imaging diagnostics, autonomous vehicle object detection, and facial recognition systems.






Day 42: Natural Language Processing (NLP) Foundations


Topics Covered: Text Preprocessing (Tokenization, Stopwords, Stemming, Lemmatization), Bag of Words (BoW), TF-IDF, Word Embeddings (Word2Vec concept).


Core Theory: Machines cannot process raw text directly. Classical NLP converts text into sparse frequency vectors (TF-IDF), while modern embeddings map words into dense continuous vector spaces where semantically similar words sit close together.


AI/ML Relevance: Building text classifiers, search engines, spam filters, and preparing text corpora for sequence models.






Day 43: Sequence Models & Introduction to Transformers


Topics Covered: Sequential Data, Recurrent Neural Networks (RNN), Vanishing Memory Problem, LSTM/GRU intuition, Self-Attention Mechanism, Transformer Architecture overview.


Core Theory: RNNs process tokens sequentially while maintaining a hidden state, though they struggle with long-range dependencies. Transformers replaced recurrence with Self-Attention, allowing models to weigh the relevance of every word to every other word in parallel.


AI/ML Relevance: Transformers are the core architecture behind Large Language Models (LLMs) like GPT, BERT, and Gemini.




Day 44: Model Deployment & MLOps Basics


Topics Covered: Model Serialization (pickle, joblib), Building REST APIs with FastAPI/Flask, Virtual Environments (requirements.txt), Git/GitHub Best Practices, Model Drift.


Core Theory: A model creates no value sitting inside a Jupyter Notebook. Serialization saves trained weights to disk so a lightweight web API can load the model and serve real-time predictions over HTTP requests.


AI/ML Relevance: Bridges the gap between data science experimentation and real-world software engineering production.



Day 45: End-to-End Capstone Project & Portfolio Review


Topics Covered: Problem Formulation, EDA, Data Cleaning Pipeline, Model Comparison & Tuning, Evaluation Report, GitHub Repository Documentation (README.md).


Core Theory: Combining every stage of the ML lifecycle—from raw SQL/CSV ingestion to feature engineering, cross-validated model selection, and API packaging—into one cohesive, reproducible project.


AI/ML Relevance: Demonstrates practical end-to-end competency to recruiters and solidifies all theoretical concepts learned across the 45-day journey.
