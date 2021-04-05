# Mobile Payment Transaction API wiki

## Purpose
This project is to record mobile payment transaction. It can be used to track user money spending health habit. Two REST API microservices are created.

* /listAllTrans with GET method
* /addTran with POST method

This project uses spring framework java microservice. Java microservices interact with MySQL database on AWS running Jetty Web Server.

For reference, please refer to the following sections:

## Schema of the database:
CREATE DATABASE mobile_pay_db;<br/>
USE mobile_pay_db;<br/>

CREATE TABLE IF NOT EXISTS trans_info (<br/>
    trans_id INT AUTO_INCREMENT PRIMARY KEY,<br/>
    first_name VARCHAR(10) NOT NULL,<br/>
    last_name VARCHAR(10) NOT NULL,<br/>
    pos_location VARCHAR(255),<br/>
    issuer_bank VARCHAR(50),<br/>
    price VARCHAR(20),<br/>
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

## Project extension:
To extend this project, I am thinking to add AI capability to provide suggestion to meet personal finance goal. I also think of this platform can extend to help user to investment the extra monthly money saved to reward user. 