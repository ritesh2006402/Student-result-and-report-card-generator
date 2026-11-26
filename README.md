# Student-result-and-report-card-generator
import javax.swing.*;
import javax.swing.border.*;
import javax.swing.table.*;
import java.awt.*;
import java.awt.event.*;
import java.awt.print.*;
import java.io.File;
import java.util.Locale;

// Class to store student information
class StudentDetails {

    String name, rollNo, course, semester, exam, session;

    StudentDetails(String name, String rollNo, String course,
                   String semester, String exam, String session) {

        this.name = name;
        this.rollNo = rollNo;
        this.course = course;
        this.semester = semester;
        this.exam = exam;
        this.session = session;
    }
}

// Main class
public class Student extends JFrame implements ActionListener {

    // CardLayout is used to switch between screens
    CardLayout cardLayout;
    JPanel mainPanel;

    // Student information fields
    JTextField nameField, rollField, courseField;
    JTextField semesterField, examField, sessionField;

    // Subject marks fields
    JTextField[] marksFields = new JTextField[5];

    // Subject names
    String[] subjects = {
        "DAA",
        "FLAT",
        "Computer Graphics",
        "Java",
        "GCCRP"
    };

    // Report card components
    JLabel studentName, rollNumber, courseName;
    JLabel semesterName, examName, sessionName;
    JLabel totalLabel, percentageLabel, gradeLabel, resultLabel;

    JTable marksTable;

    // Data for result calculation
    int[] marks = new int[5];
    String[] grades = new String[5];

    int total;
    double percentage;

    StudentDetails student;

    // Colors
    Color maroon = new Color(155, 38, 56);
    Color lightBackground = new Color(245, 245, 245);

    // Constructor
    Student() {

        setTitle("JECRC University - Student Report Card System");

        setSize(950, 750);

        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);

        setLocationRelativeTo(null);

        setResizable(false);

        // Create CardLayout
        cardLayout = new CardLayout();

        mainPanel = new JPanel(cardLayout);

        // Add both screens
        mainPanel.add(createInputScreen(), "INPUT");
        mainPanel.add(createReportScreen(), "REPORT");

        add(mainPanel);

        // Initially show input screen
        cardLayout.show(mainPanel, "INPUT");

        setVisible(true);
    }

    // Method to calculate grade
    String calculateGrade(double marks) {

        if (marks >= 90)
            return "A+";

        else if (marks >= 80)
            return "A";

        else if (marks >= 70)
            return "B+";

        else if (marks >= 60)
            return "B";

        else if (marks >= 50)
            return "C";

        else if (marks >= 40)
            return "D";

        else
            return "F";
    }

    // Method to create a heading label
    JLabel createHeading(String text, int size) {

        JLabel label = new JLabel(text);

        label.setFont(new Font("Arial", Font.BOLD, size));

        label.setForeground(maroon);

        return label;
    }

    // Method to create a form label
    JLabel createLabel(String text) {

        JLabel label = new JLabel(text);

        label.setFont(new Font("Arial", Font.PLAIN, 15));

        return label;
    }

    // Method to create a text field
    JTextField createTextField() {

        JTextField field = new JTextField(20);

        field.setFont(new Font("Arial", Font.PLAIN, 14));

        field.setPreferredSize(new Dimension(250, 32));

        return field;
    }

    // First screen: Student information and marks
    JPanel createInputScreen() {

        JPanel panel = new JPanel(new BorderLayout());

        panel.setBackground(lightBackground);

        // University heading
        JPanel header = new JPanel();

        header.setBackground(Color.WHITE);

        header.setBorder(new EmptyBorder(15, 10, 15, 10));

        JLabel title = createHeading(
            "JECRC UNIVERSITY", 27
        );

        JLabel subtitle = new JLabel(
            "STUDENT REPORT CARD GENERATION SYSTEM"
        );

        subtitle.setFont(new Font("Arial", Font.BOLD, 16));

        header.setLayout(new GridLayout(2, 1, 5, 5));

        header.add(title);

        header.add(subtitle);

        panel.add(header, BorderLayout.NORTH);

        // Main form
        JPanel form = new JPanel(new GridBagLayout());

        form.setBackground(lightBackground);

        form.setBorder(new EmptyBorder(20, 50, 20, 50));

        GridBagConstraints gbc = new GridBagConstraints();

        gbc.insets = new Insets(8, 12, 8, 12);

        gbc.fill = GridBagConstraints.HORIZONTAL;

        // Student details heading
        JLabel detailsHeading = createHeading(
            "STUDENT DETAILS", 19
        );

        gbc.gridx = 0;
        gbc.gridy = 0;
        gbc.gridwidth = 2;

        form.add(detailsHeading, gbc);

        gbc.gridwidth = 1;

        // Student name
        gbc.gridx = 0;
        gbc.gridy = 1;

        form.add(createLabel("Student Name:"), gbc);

        nameField = createTextField();

        gbc.gridx = 1;

        form.add(nameField, gbc);

        // Roll number
        gbc.gridx = 0;
        gbc.gridy = 2;

        form.add(createLabel("Roll Number:"), gbc);

        rollField = createTextField();

        gbc.gridx = 1;

        form.add(rollField, gbc);

        // Course
        gbc.gridx = 0;
        gbc.gridy = 3;

        form.add(createLabel("Course:"), gbc);

        courseField = createTextField();

        gbc.gridx = 1;

        form.add(courseField, gbc);

        // Semester
        gbc.gridx = 0;
        gbc.gridy = 4;

        form.add(createLabel("Semester:"), gbc);

        semesterField = createTextField();

        gbc.gridx = 1;

        form.add(semesterField, gbc);

        // Examination
        gbc.gridx = 0;
        gbc.gridy = 5;

        form.add(createLabel("Examination:"), gbc);

        examField = createTextField();

        gbc.gridx = 1;

        form.add(examField, gbc);

        // Academic session
        gbc.gridx = 0;
        gbc.gridy = 6;

        form.add(createLabel("Academic Session:"), gbc);

        sessionField = createTextField();

        gbc.gridx = 1;

        form.add(sessionField, gbc);

        // Subject heading
        JLabel marksHeading = createHeading(
            "ENTER SUBJECT MARKS (OUT OF 100)", 19
        );

        gbc.gridx = 0;
        gbc.gridy = 7;
        gbc.gridwidth = 2;

        form.add(marksHeading, gbc);

        gbc.gridwidth = 1;

        // Create marks fields
        for (int i = 0; i < subjects.length; i++) {

            gbc.gridx = 0;
            gbc.gridy = 8 + i;

            form.add(createLabel(subjects[i] + ":"), gbc);

            marksFields[i] = createTextField();

            gbc.gridx = 1;

            form.add(marksFields[i], gbc);
        }

        // Generate button
        JButton generateButton = new JButton(
            "GENERATE REPORT CARD"
        );

        generateButton.setFont(
            new Font("Arial", Font.BOLD, 15)
        );

        generateButton.setBackground(maroon);

        generateButton.setForeground(Color.WHITE);

        generateButton.setFocusPainted(false);

        generateButton.addActionListener(this);

        gbc.gridx = 0;
        gbc.gridy = 13;
        gbc.gridwidth = 2;

        gbc.fill = GridBagConstraints.NONE;

        form.add(generateButton, gbc);

        panel.add(form, BorderLayout.CENTER);

        return panel;
    }

    // Second screen: Final report card
    JPanel createReportScreen() {

        JPanel screen = new JPanel(new BorderLayout());

        screen.setBackground(lightBackground);

        // Report card content
        JPanel report = new JPanel();

        report.setBackground(Color.WHITE);

        report.setLayout(new BoxLayout(report, BoxLayout.Y_AXIS));

        report.setBorder(
            new CompoundBorder(
                new LineBorder(maroon, 2),
                new EmptyBorder(20, 35, 20, 35)
            )
        );

        // University logo
        JLabel logoLabel = new JLabel();

        logoLabel.setAlignmentX(Component.CENTER_ALIGNMENT);

        File logoFile = new File("logo.png");

        if (logoFile.exists()) {

            ImageIcon original = new ImageIcon("logo.png");

            Image scaled = original.getImage().getScaledInstance(
                110, 110, Image.SCALE_SMOOTH
            );

            logoLabel.setIcon(new ImageIcon(scaled));

        } else {

            logoLabel.setText("JECRC LOGO");

            logoLabel.setFont(
                new Font("Arial", Font.BOLD, 18)
            );

            logoLabel.setForeground(maroon);
        }

        report.add(logoLabel);

        report.add(Box.createVerticalStrut(8));

        JLabel university = createHeading(
            "JECRC UNIVERSITY", 26
        );

        university.setAlignmentX(Component.CENTER_ALIGNMENT);

        report.add(university);

        JLabel location = new JLabel("JAIPUR, RAJASTHAN");

        location.setAlignmentX(Component.CENTER_ALIGNMENT);

        report.add(location);

        JLabel motto = new JLabel("BUILD YOUR WORLD");

        motto.setFont(new Font("Arial", Font.BOLD, 13));

        motto.setAlignmentX(Component.CENTER_ALIGNMENT);

        report.add(motto);

        report.add(Box.createVerticalStrut(10));

        JLabel reportTitle = createHeading(
            "STUDENT REPORT CARD", 22
        );

        reportTitle.setAlignmentX(Component.CENTER_ALIGNMENT);

        report.add(reportTitle);

        report.add(Box.createVerticalStrut(20));

        // Student details heading
        report.add(createHeading("STUDENT DETAILS", 18));

        report.add(Box.createVerticalStrut(8));

        // Student details table
        String[] detailColumns = {
            "Particulars", "Information"
        };

        Object[][] detailData = {
            {"Student Name", ""},
            {"Roll Number", ""},
            {"Course", ""},
            {"Semester", ""},
            {"Examination", ""},
            {"Academic Session", ""}
        };

        JTable detailsTable = new JTable(
            detailData, detailColumns
        );

        styleTable(detailsTable);

        report.add(new JScrollPane(detailsTable));

        // Save references to table values
        studentName = new JLabel();
        rollNumber = new JLabel();
        courseName = new JLabel();
        semesterName = new JLabel();
        examName = new JLabel();
        sessionName = new JLabel();

        // Subject performance heading
        report.add(Box.createVerticalStrut(18));

        report.add(
            createHeading("SUBJECT-WISE PERFORMANCE", 18)
        );

        report.add(Box.createVerticalStrut(8));

        // Marks table
        String[] columns = {
            "Subject", "Marks (100)", "Grade"
        };

        Object[][] data = new Object[5][3];

        for (int i = 0; i < 5; i++) {

            data[i][0] = subjects[i];

            data[i][1] = "";

            data[i][2] = "";
        }

        marksTable = new JTable(data, columns);

        styleTable(marksTable);

        report.add(new JScrollPane(marksTable));

        // Result summary
        report.add(Box.createVerticalStrut(18));

        report.add(
            createHeading("RESULT SUMMARY", 18)
        );

        totalLabel = new JLabel("Total Marks: ");

        percentageLabel = new JLabel("Percentage: ");

        gradeLabel = new JLabel("Overall Grade: ");

        resultLabel = new JLabel("FINAL RESULT: ");

        totalLabel.setFont(new Font("Arial", Font.PLAIN, 15));

        percentageLabel.setFont(
            new Font("Arial", Font.PLAIN, 15)
        );

        gradeLabel.setFont(new Font("Arial", Font.PLAIN, 15));

        resultLabel.setFont(
            new Font("Arial", Font.BOLD, 21)
        );

        resultLabel.setForeground(new Color(0, 128, 0));

        report.add(totalLabel);

        report.add(percentageLabel);

        report.add(gradeLabel);

        report.add(Box.createVerticalStrut(10));

        resultLabel.setAlignmentX(Component.CENTER_ALIGNMENT);

        report.add(resultLabel);

        // Signature section
        report.add(Box.createVerticalStrut(40));

        JPanel signatures = new JPanel(
            new GridLayout(1, 2, 80, 10)
        );

        signatures.setBackground(Color.WHITE);

        signatures.add(new JLabel(
            "<html>____________________<br>"
            + "Controller of Examinations</html>",
            SwingConstants.CENTER
        ));

        signatures.add(new JLabel(
            "<html>____________________<br>"
            + "Student Signature</html>",
            SwingConstants.CENTER
        ));

        report.add(signatures);

        // Scroll pane
        JScrollPane scrollPane = new JScrollPane(report);

        scrollPane.setBorder(
            new EmptyBorder(15, 25, 15, 25)
        );

        screen.add(scrollPane, BorderLayout.CENTER);

        // Bottom buttons
        JPanel buttonPanel = new JPanel();

        buttonPanel.setBackground(lightBackground);

        JButton backButton = new JButton("BACK");

        JButton printButton = new JButton("PRINT REPORT");

        backButton.addActionListener(this);

        printButton.addActionListener(this);

        buttonPanel.add(backButton);

        buttonPanel.add(printButton);

        screen.add(buttonPanel, BorderLayout.SOUTH);

        return screen;
    }

    // Method to style JTable
    void styleTable(JTable table) {

        table.setRowHeight(30);

        table.setFont(new Font("Arial", Font.PLAIN, 13));

        table.setEnabled(false);

        JTableHeader header = table.getTableHeader();

        header.setBackground(maroon);

        header.setForeground(Color.WHITE);

        header.setFont(new Font("Arial", Font.BOLD, 13));
    }

    // Method to generate report
    void generateReport() {

        // Check empty student details
        if (nameField.getText().trim().isEmpty()
            || rollField.getText().trim().isEmpty()
            || courseField.getText().trim().isEmpty()
            || semesterField.getText().trim().isEmpty()
            || examField.getText().trim().isEmpty()
            || sessionField.getText().trim().isEmpty()) {

            JOptionPane.showMessageDialog(
                this,
                "Please fill in all student details."
            );

            return;
        }

        // Accept and validate marks
        total = 0;

        boolean pass = true;

        try {

            for (int i = 0; i < marksFields.length; i++) {

                marks[i] = Integer.parseInt(
                    marksFields[i].getText().trim()
                );

                if (marks[i] < 0 || marks[i] > 100) {

                    JOptionPane.showMessageDialog(
                        this,
                        "Marks must be between 0 and 100."
                    );

                    marksFields[i].requestFocus();

                    return;
                }

                grades[i] = calculateGrade(marks[i]);

                total = total + marks[i];

                if (marks[i] < 40) {

                    pass = false;
                }
            }

        } catch (NumberFormatException e) {

            JOptionPane.showMessageDialog(
                this,
                "Please enter valid numerical marks."
            );

            return;
        }

        // Create student object
        student = new StudentDetails(
            nameField.getText().trim(),
            rollField.getText().trim(),
            courseField.getText().trim(),
            semesterField.getText().trim(),
            examField.getText().trim(),
            sessionField.getText().trim()
        );

        // Calculate percentage
        percentage = (total / 500.0) * 100;

        String overallGrade = calculateGrade(percentage);

        String result = pass ? "PASS" : "FAIL";

        // Update student details table
        JTable detailsTable = findDetailsTable();

        if (detailsTable != null) {

            detailsTable.setValueAt(student.name, 0, 1);

            detailsTable.setValueAt(student.rollNo, 1, 1);

            detailsTable.setValueAt(student.course, 2, 1);

            detailsTable.setValueAt(student.semester, 3, 1);

            detailsTable.setValueAt(student.exam, 4, 1);

            detailsTable.setValueAt(student.session, 5, 1);
        }

        // Update marks table
        for (int i = 0; i < 5; i++) {

            marksTable.setValueAt(marks[i], i, 1);

            marksTable.setValueAt(grades[i], i, 2);
        }

        // Update summary
        totalLabel.setText("Total Marks: " + total + " / 500");

        percentageLabel.setText(
            "Percentage: "
            + String.format(Locale.US, "%.2f%%", percentage)
        );

        gradeLabel.setText(
            "Overall Grade: " + overallGrade
        );

        resultLabel.setText("FINAL RESULT: " + result);

        if (pass) {

            resultLabel.setForeground(new Color(0, 128, 0));

        } else {

            resultLabel.setForeground(Color.RED);
        }

        // Switch to report screen
        cardLayout.show(mainPanel, "REPORT");
    }

    // Find the student details table
    JTable findDetailsTable() {

        return findTable(mainPanel);
    }

    // Recursively search for the details table
    JTable findTable(Container container) {

        for (Component component : container.getComponents()) {

            if (component instanceof JTable) {

                JTable table = (JTable) component;

                if (table.getColumnCount() == 2) {

                    return table;
                }
            }

            if (component instanceof Container) {

                JTable found = findTable((Container) component);

                if (found != null) {

                    return found;
                }
            }
        }

        return null;
    }

    // Print report card
    void printReport() {

        PrinterJob job = PrinterJob.getPrinterJob();

        job.setJobName("Student Report Card");

        job.setPrintable(new Printable() {

            public int print(
                Graphics graphics,
                PageFormat pageFormat,
                int pageIndex
            ) throws PrinterException {

                if (pageIndex > 0) {

                    return NO_SUCH_PAGE;
                }

                Graphics2D g2 = (Graphics2D) graphics;

                g2.translate(
                    pageFormat.getImageableX(),
                    pageFormat.getImageableY()
                );

                double scaleX =
                    pageFormat.getImageableWidth() / 900.0;

                double scaleY =
                    pageFormat.getImageableHeight() / 1000.0;

                double scale = Math.min(scaleX, scaleY);

                g2.scale(scale, scale);

                JPanel report = (JPanel)
                    ((JViewport)
                    ((JScrollPane)
                    ((JPanel) mainPanel.getComponent(1))
                    .getComponent(0)).getViewport())
                    .getView();

                report.printAll(g2);

                return PAGE_EXISTS;
            }
        });

        if (job.printDialog()) {

            try {

                job.print();

            } catch (PrinterException e) {

                JOptionPane.showMessageDialog(
                    this,
                    "Printing error: " + e.getMessage()
                );
            }
        }
    }

    // Handle button clicks
    public void actionPerformed(ActionEvent e) {

        String command = e.getActionCommand();

        if (command.equals("GENERATE REPORT CARD")) {

            generateReport();
        }

        else if (command.equals("BACK")) {

            cardLayout.show(mainPanel, "INPUT");
        }

        else if (command.equals("PRINT REPORT")) {

            printReport();
        }
    }

    // Main method
    public static void main(String[] args) {

        SwingUtilities.invokeLater(() -> {

            new Student();
        });
    }
}
