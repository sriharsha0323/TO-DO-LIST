# TO-DO-LIST

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My To-Do List</title>
    <link rel="stylesheet" href="style.css">
</head>

<body>

    <div class="container">

        <header>
            <h1>My To-Do List</h1>
            <p>Organise your daily activities</p>
        </header>

        <section class="stats">
            <div class="stat">
                <h3 id="total">0</h3>
                <p>Total Tasks</p>
            </div>

            <div class="stat">
                <h3 id="pending">0</h3>
                <p>Pending</p>
            </div>

            <div class="stat">
                <h3 id="completed">0</h3>
                <p>Completed</p>
            </div>
        </section>

        <section class="task-form">
            <input
                type="text"
                id="taskInput"
                placeholder="Enter a new task..."
            >

            <button id="addButton">Add Task</button>
        </section>

        <section class="task-section">
            <h2>My Tasks</h2>
            <div id="taskList"></div>
        </section>

    </div>

    <script>
        async function request(path, method = "GET", data = null) {
            const options = { method };

            if (data !== null) {
                options.headers = {
                    "Content-Type": "application/json"
                };
                options.body = JSON.stringify(data);
            }

            const response = await fetch("/api/" + path, options);

            if (!response.ok) {
                throw new Error("Request failed: " + response.status);
            }

            if (response.status === 204) return null;
            return response.json();
        }

        async function loadTasks() {
            try {
                const tasks = await request("tasks");
                const list = document.getElementById("taskList");

                list.replaceChildren();

                tasks.forEach(task => {
                    const card = document.createElement("div");
                    card.className = "task-card";

                    const title = document.createElement("span");
                    title.textContent = task.title;

                    if (task.completed) {
                        title.classList.add("done");
                    }

                    const actions = document.createElement("div");
                    actions.className = "actions";

                    const completeButton = document.createElement("button");
                    completeButton.textContent =
                        task.completed ? "Undo" : "Complete";

                    completeButton.onclick = async () => {
                        await request(
                            "tasks/" + task.id + "/status",
                            "PATCH",
                            { completed: !task.completed }
                        );
                        loadTasks();
                    };

                    const editButton = document.createElement("button");
                    editButton.textContent = "Edit";

                    editButton.onclick = async () => {
                        const newTitle = prompt("Edit task:", task.title);

                        if (newTitle && newTitle.trim()) {
                            await request("tasks/" + task.id, "PUT", {
                                title: newTitle.trim()
                            });
                            loadTasks();
                        }
                    };

                    const deleteButton = document.createElement("button");
                    deleteButton.textContent = "Delete";
                    deleteButton.className = "delete";

                    deleteButton.onclick = async () => {
                        if (confirm("Delete this task?")) {
                            await request("tasks/" + task.id, "DELETE");
                            loadTasks();
                        }
                    };

                    actions.append(
                        completeButton,
                        editButton,
                        deleteButton
                    );

                    card.append(title, actions);
                    list.appendChild(card);
                });

                document.getElementById("total").textContent = tasks.length;
                document.getElementById("completed").textContent =
                    tasks.filter(t => t.completed).length;
                document.getElementById("pending").textContent =
                    tasks.filter(t => !t.completed).length;

            } catch (error) {
                alert("Unable to load tasks. " + error.message);
            }
        }

        async function addTask() {
            const input = document.getElementById("taskInput");
            const title = input.value.trim();

            if (!title) {
                alert("Please enter a task.");
                return;
            }

            try {
                await request("tasks", "POST", { title });
                input.value = "";
                loadTasks();
            } catch (error) {
                alert(error.message);
            }
        }

        document.getElementById("addButton").onclick = addTask;

        document.getElementById("taskInput").addEventListener(
            "keydown",
            event => {
                if (event.key === "Enter") addTask();
            }
        );

        loadTasks();
    </script>

</body>
</html>
