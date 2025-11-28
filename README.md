<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Classroom Attendance App</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f5f5f5;
      margin: 0;
      padding: 20px;
    }

    .app {
      max-width: 800px;
      margin: 0 auto;
      background: #ffffff;
      padding: 20px 25px;
      border-radius: 12px;
      box-shadow: 0 4px 10px rgba(0, 0, 0, 0.08);
    }

    h1 {
      text-align: center;
      margin-top: 0;
    }

    .controls {
      display: flex;
      justify-content: flex-end;
      margin-bottom: 15px;
      gap: 10px;
      flex-wrap: wrap;
    }

    button {
      padding: 6px 12px;
      border-radius: 6px;
      border: none;
      cursor: pointer;
      font-size: 14px;
    }

    .btn-present {
      background-color: #4caf50;
      color: white;
    }

    .btn-absent {
      background-color: #f44336;
      color: white;
    }

    .btn-reset {
      background-color: #2196f3;
      color: white;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      margin-top: 10px;
    }

    th, td {
      border: 1px solid #ddd;
      padding: 8px;
      text-align: center;
    }

    th {
      background-color: #f0f0f0;
    }

    .badge {
      padding: 4px 10px;
      border-radius: 12px;
      font-size: 12px;
      font-weight: bold;
    }

    .badge-present {
      background-color: #e8f5e9;
      color: #2e7d32;
    }

    .badge-absent {
      background-color: #ffebee;
      color: #c62828;
    }

    .summary {
      margin-top: 15px;
      display: flex;
      justify-content: space-between;
      font-weight: bold;
    }

    .summary span {
      padding: 4px 8px;
      border-radius: 6px;
    }

    .summary-present {
      background-color: #e8f5e9;
      color: #2e7d32;
    }

    .summary-absent {
      background-color: #ffebee;
      color: #c62828;
    }
  </style>
</head>
<body>
  <div id="root"></div>

  <!-- React & Babel -->
  <script src="https://unpkg.com/react@18/umd/react.development.js" crossorigin></script>
  <script src="https://unpkg.com/react-dom@18/umd/react-dom.development.js" crossorigin></script>
  <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>

  <script type="text/babel">
    const { useReducer } = React;

    // Initial students list
    const initialStudents = [
      { id: 1, name: "Sai", status: "absent" },
      { id: 2, name: "Praneeth", status: "absent" },
      { id: 3, name: "Kumar", status: "absent" },
      { id: 4, name: "Adhithya", status: "absent" },
      { id: 5, name: "Mahi", status: "absent" },
      { id: 6, name: "Manasa", status: "absent" },
      { id: 7, name: "Rihari", status: "absent" },
      { id: 8, name: "Sohit", status: "absent" },
      { id: 9, name: "Tapas", status: "absent" }
    ];

    // Reducer function to handle multiple actions
    function attendanceReducer(state, action) {
      switch (action.type) {
        case "MARK_PRESENT":
          return state.map(student =>
            student.id === action.id
              ? { ...student, status: "present" }
              : student
          );
        case "MARK_ABSENT":
          return state.map(student =>
            student.id === action.id
              ? { ...student, status: "absent" }
              : student
          );
        case "RESET":
          return state.map(student => ({ ...student, status: "absent" }));
        default:
          return state;
      }
    }

    function AttendanceApp() {
      const [students, dispatch] = useReducer(attendanceReducer, initialStudents);

      const presentCount = students.filter(s => s.status === "present").length;
      const absentCount = students.length - presentCount;

      return (
        <div className="app">
          <h1>Classroom Attendance</h1>

          <div className="controls">
            <button
              className="btn-reset"
              onClick={() => dispatch({ type: "RESET" })}
            >
              Reset All
            </button>
          </div>

          <table>
            <thead>
              <tr>
                <th>Roll No.</th>
                <th>Student Name</th>
                <th>Status</th>
                <th>Mark Attendance</th>
              </tr>
            </thead>
            <tbody>
              {students.map((student, index) => (
                <tr key={student.id}>
                  <td>{index + 1}</td>
                  <td>{student.name}</td>
                  <td>
                    <span
                      className={
                        "badge " +
                        (student.status === "present"
                          ? "badge-present"
                          : "badge-absent")
                      }
                    >
                      {student.status.toUpperCase()}
                    </span>
                  </td>
                  <td>
                    <button
                      className="btn-present"
                      onClick={() =>
                        dispatch({ type: "MARK_PRESENT", id: student.id })
                      }
                    >
                      Present
                    </button>
                    &nbsp;
                    <button
                      className="btn-absent"
                      onClick={() =>
                        dispatch({ type: "MARK_ABSENT", id: student.id })
                      }
                    >
                      Absent
                    </button>
                  </td>
                </tr>
              ))}
            </tbody>
          </table>

          <div className="summary">
            <span className="summary-present">
              Total Present: {presentCount}
            </span>
            <span className="summary-absent">
              Total Absent: {absentCount}
            </span>
          </div>
        </div>
      );
    }

    const root = ReactDOM.createRoot(document.getElementById("root"));
    root.render(<AttendanceApp />);
  </script>
</body>
</html>
# end-sem-
