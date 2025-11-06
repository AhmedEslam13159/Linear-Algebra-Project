def get_matrix_from_user():
    """Get the augmented matrix from user input"""
    print("Enter the augmented matrix (equations)")
    print("Enter each row separately, with numbers separated by spaces")
    print("Example: 2 1 -1 8")
    
    rows = int(input("How many rows in the matrix? "))
    matrix = []
    
    for i in range(rows):
        while True:
            try:
                row_input = input(f"Enter row {i+1}: ")
                row = [float(x) for x in row_input.split()]
                matrix.append(row)
                break
            except ValueError:
                print("Input error! Make sure to enter only numbers separated by spaces")
    
    return matrix

def rref_with_steps(A):
    """Convert augmented matrix to Reduced Row Echelon Form with steps"""
    A = [row[:] for row in A]
    steps = []
    rows = len(A)
    cols = len(A[0])
    
    lead = 0
    for r in range(rows):
        if lead >= cols:
            break
        
        # Find non-zero row in current column
        i = r
        while i < rows and abs(A[i][lead]) < 1e-10:
            i += 1
        if i == rows:
            lead += 1
            continue
        
        # Swap rows if needed
        if i != r:
            A[i], A[r] = A[r], A[i]
            steps.append(f"Swap R{i+1} with R{r+1}")
            steps.append(matrix_to_string(A))
        
        # Make pivot element = 1
        if abs(A[r][lead] - 1) > 1e-10:
            divisor = A[r][lead]
            for j in range(cols):
                A[r][j] /= divisor
            if divisor != 1:
                steps.append(f"R{r+1} ÷ {format_number(divisor)} → R{r+1}")
            else:
                steps.append(f"R{r+1} → R{r+1}")  # If already 1
            steps.append(matrix_to_string(A))
        
        # Eliminate elements in current column from other rows
        for i in range(rows):
            if i != r and abs(A[i][lead]) > 1e-10:
                factor = A[i][lead]
                for j in range(cols):
                    A[i][j] -= factor * A[r][j]
                
                # Record step in required format
                if factor > 0:
                    steps.append(f"R{i+1} - {format_number(factor)}×R{r+1} → R{i+1}")
                else:
                    steps.append(f"R{i+1} + {format_number(-factor)}×R{r+1} → R{i+1}")
                steps.append(matrix_to_string(A))
        
        lead += 1
    
    return A, steps

def format_number(num):
    """Format numbers for proper display"""
    if abs(num - round(num)) < 1e-10:
        return str(int(round(num)))
    else:
        return f"{num:.4f}"

def matrix_to_string(matrix):
    """Convert matrix to string for display"""
    result = "[\n"
    for row in matrix:
        result += " ["
        for j, val in enumerate(row):
            if abs(val) < 1e-10:
                result += "0"
            else:
                result += format_number(val)
            if j < len(row) - 1:
                result += ", "
        result += "]\n"
    result += "]"
    return result

def print_solution(matrix):
    """Print final solution"""
    print("\n" + "="*50)
    print("Final Solution:")
    print("="*50)
    
    rows = len(matrix)
    cols = len(matrix[0])
    
    for i in range(rows):
        # Check if row contains valid equation
        non_zero_found = False
        for j in range(cols-1):
            if abs(matrix[i][j]) > 1e-10:
                non_zero_found = True
                break
        
        if non_zero_found:
            solution = matrix[i][cols-1]
            print(f"x_{i+1} = {format_number(solution)}")
        else:
            if abs(matrix[i][cols-1]) > 1e-10:
                print(f"Equation {i+1}: No solution (0 = {format_number(matrix[i][cols-1])})")
            else:
                print(f"Equation {i+1}: Infinite solutions")

def main():
    """Main program"""
    print("Matrix Solver using Reduced Row Echelon Form")
    print("="*50)
    
    # Get matrix from user
    matrix = get_matrix_from_user()
    
    print("\nMatrix you entered:")
    print(matrix_to_string(matrix))
    
    # Calculate final result first
    result, steps = rref_with_steps(matrix)
    
    print("\n" + "="*50)
    print("Final Result (RREF):")
    print("="*50)
    print(matrix_to_string(result))
    
    # Display final solution
    print_solution(result)
    
    # Display steps
    print("\n" + "="*50)
    print("Solution Steps:")
    print("="*50)
    
    for i, step in enumerate(steps, 1):
        if i % 2 == 1:  # Odd steps are operations
            print(f"Step {(i+1)//2}: {step}")
        else:  # Even steps are matrix after application
            print(f"After application:")
            print(step)
            print("-" * 30)

# Run the program
if __name__ == "__main__":
    main()

