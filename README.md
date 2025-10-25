id INT AUTO_INCREMENT PRIMARY KEY,
name VARCHAR(100),
email VARCHAR(150),
age INT
package util;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;

public class DatabaseUtil {
    private static final String URL = "jdbc:mysql://localhost:3306/student_db?useSSL=false&serverTimezone=UTC";
    private static final String USER = "your_db_user";
    private static final String PASSWORD = "your_db_password";

    static {
        try {
            Class.forName("com.mysql.cj.jdbc.Driver");  // load driver
        } catch (ClassNotFoundException e) {
            e.printStackTrace();
        }
    }

    public static Connection getConnection() throws SQLException {
        return DriverManager.getConnection(URL, USER, PASSWORD);
    }
}
package model;

public class Student {
    private int id;
    private String name;
    private String email;
    private int age;

    public Student() { }

    public Student(int id, String name, String email, int age) {
        this.id = id;
        this.name = name;
        this.email = email;
        this.age = age;
    }

    // getters & setters
    public int getId() { return id; }
    public void setId(int id) { this.id = id; }

    public String getName() { return name; }
    public void setName(String name) { this.name = name; }

    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }

    public int getAge() { return age; }
    public void setAge(int age) { this.age = age; }

    @Override
    public String toString() {
        return "Student [id=" + id 
          + ", name=" + name 
          + ", email=" + email 
          + ", age=" + age + "]";
    }
}
package model;

import util.DatabaseUtil;

import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;

public class StudentDAO {

    public Student getStudentById(int id) throws SQLException {
        String sql = "SELECT * FROM students WHERE id = ?";
        try (Connection conn = DatabaseUtil.getConnection();
             PreparedStatement ps = conn.prepareStatement(sql)) {
            ps.setInt(1, id);
            try (ResultSet rs = ps.executeQuery()) {
                if (rs.next()) {
                    Student s = new Student();
                    s.setId(rs.getInt("id"));
                    s.setName(rs.getString("name"));
                    s.setEmail(rs.getString("email"));
                    s.setAge(rs.getInt("age"));
                    return s;
                }
            }
        }
        return null;  // not found
    }
}
package view;

import model.Student;

import java.util.Scanner;

public class StudentView {
    private Scanner scanner = new Scanner(System.in);

    public int getStudentId() {
        System.out.print("Enter student ID: ");
        return scanner.nextInt();
    }

    public void showStudent(Student s) {
        if (s != null) {
            System.out.println("Student Details:");
            System.out.println(s);
        } else {
            System.out.println("Student not found!");
        }
    }
}
package controller;

import model.Student;
import model.StudentDAO;
import view.StudentView;

import java.sql.SQLException;

public class StudentController {
    private StudentView view;
    private StudentDAO dao;

    public StudentController(StudentView view, StudentDAO dao) {
        this.view = view;
        this.dao = dao;
    }

    public void fetchStudentById() {
        int id = view.getStudentId();
        try {
            Student s = dao.getStudentById(id);
            view.showStudent(s);
        } catch (SQLException e) {
            System.out.println("Error fetching student: " + e.getMessage());
            e.printStackTrace();
        }
    }
}
import controller.StudentController;
import model.StudentDAO;
import view.StudentView;

public class App {
    public static void main(String[] args) {
        StudentView view = new StudentView();
        StudentDAO dao = new StudentDAO();
        StudentController controller = new StudentController(view, dao);

        controller.fetchStudentById();

        // you could loop/menu expand further for more operations
    }
}
