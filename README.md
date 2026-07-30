"# laosambathsw15.io" 
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/css/bootstrap.min.css" rel="stylesheet" integrity="sha384-sRIl4kxILFvY47J16cr9ZwB07vP4J8+LH7qKQnuqkuIAvNWLzeN8tE5YBujZqJLB" crossorigin="anonymous">
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.13.1/font/bootstrap-icons.min.css">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link rel="stylesheet" href="../CSS/bootstrap.css">
    <title>Document</title>
</head>
<body>
    <div class="container">
        <form id="userForm" class="row justtify-content-senter align-items-center">
            <div class="col-4">
                <h1 class="text-promary h3 mt-4">
                        LIST INFORMATION BOOTSTRAP
                </h1>
            </div>
            <div class="container">
                <label for="fullname" class="form-label">Fullname : </label>
                <div class="input-group">
                    <span class="input-group-text">
                        <i class="bi bi-person"></i>
                    </span>
                <input type="text" class="form-control" id="fullname" placeholder="Enter your fullname">
                </div>
            </div><br><br><br><br>

            <div class="form-group">
                <label for="gender" class="form-label">Gender:</label><br>
                <div class="form-check form-check-inline">
                    <input class = "form-check-input" type = "radio" name = "gender" value = "Male">
                    <label class="form-check-label" for="Male">Male</label>
                </div>

                <div class="form-check form-check-inline">
                    <input class = "form-check-input" type = "radio" name = "gender" value = "Female" check>
                    <label class="form-check-label" for="Female">Female</label>
                </div>
            </div>

            <div class="form-group">
                <label for="password" class="form-label">Password : </label>
                <div class="input-group">
                    <span class="input-group-text">
                        <i class="bi bi-key"></i>
                    </span>
                    <input type="password" class="form-control" id="password" placeholder="Enter your password">
                </div>
            </div><br><br><br><br>

            <div class="forn-group">
                <label for="dateofbirth" class="form-label">Date Of Birth</label>
                <input type="date" class="form-control" id="dob">
            </div><br><br><br><br>

            <div class="forn-group">
               <label for="salary" class="form-label">Salary</label>
                                <div class="input-group">
                    <span class="input-group-text">
                        <i class="bi bi-currency-dollar"></i>
                    </span>
                    <input type="number" class="form-control" id="salary" min="0" step="0.01" placeholder="Enter your salary">
                </div>
            </div>

                <div class="form-group mt-3">
                    <label for="dateofbirth" class="form-label">Room:</label> 
                    <div class="form-check form-check-inline">
                        <input class="form-check-input" type="checkbox" value="1A" name="room" checked>
                        <label class="form-check-label" for="1A">1A</label>
                    </div>  
                    <div class="form-check form-check-inline">
                        <input class="form-check-input" type="checkbox" value="2A">
                        <label class="form-check-label" for="2A">2A</label>
                    </div>  
                    <div class="form-check form-check-inline">
                        <input class="form-check-input" type="checkbox" value="3A">
                        <label class="form-check-label" for="3A">3A</label>
                    </div>  
                    <div class="form-check form-check-inline">
                        <input class="form-check-input" type="checkbox" value="4A">
                        <label class="form-check-label" for="4A">4A</label>
                    </div>  
                    <div class="form-check form-check-inline">
                        <input class="form-check-input" type="checkbox" value="5A" name="room">
                        <label class="form-check-label" for="5A">5A</label>
                    </div>  
                </div>

            <div class = "from-group">
                <label for="subject" class="form-label">Subject</label>
                <select class="form-select" id="subject">
                    <option value="">-- Select Your Subject ---</option>
                    <option value="IT" selected>IT</option>
                    <option value="DESIGN" selected>DESIGN</option>
                    <option value="Marketing" selected>Marketing</option>
                    <option value="Accounting" selected>Accounting</option>
                </select>
            </div><br><br><br><br>

            <div class="text-center">
                <button class="btn btn-success w-25" >Submit</button>
                <button class="btn btn-danger w-25" >Reset</button>
            </div>

            <div id="result" class="mt-3">

            </div>
        </form>
    </div>
</body>
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/js/bootstrap.bundle.min.js" integrity="sha384-FKyoEForCGlyvwx9Hj09JcYn3nv7wiPVlz7YYwJrWVcXK/BmnVDxM+D2scQbITxI" crossorigin="anonymous"></script>
<script src="../JS/bootstrap.js"></script>
</html>
