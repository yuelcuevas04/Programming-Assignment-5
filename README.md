# Programming-Assignment-5
## Introduction to MATLAB Programming

    %% Benedict Ymanuel B. Cuevas
    %% 2ECE-C

    % Problem 1
    A = [2 0 1 8 0 -2; 3 4 7 3 7 6; -6 4 -1 2 5 9] 
    % Executing Tranpose A which make the rows into columns
    A'

    A.'

    % Matrix B
    B = [(3+j*2) (-6-j*7) (1-j); (-5+j*2) (3+j) (1+j*7); (4-j*3) (7+j*8) (j*3)]
    % Performing Transpose B which makes the rows into columns
    B' 

    B.'

    % Problem 2
    % Linear equations converted into matrix called X
    X = [3 4 -3 pi 1; 1 -1 5 -4 6; 3 -sqrt(5) -1 7 -9; 7 4 -7 8 2; 9 csc(3) -11 (-6/5) 2]

    % Constant term converted into vector matrix called Y
    Y = [1; 12; -7; 2; 0]

    % Inverse Method
    x_inverse = inv(X)*Y; % This code inverses the matrix X

    %Displays the Inverse method of X
    disp('Inverse method:') 
    disp(x_inverse)

    % Cramers Rule
    n = length(Y); %Get the number of elements based on the vector Y's length
    x_cramer = zeros(n,1); %Initialize solution vector using zeros

    for j = 1:n %Loop through each column index
        Xj = X; %Make a cope of the original matrix X
        Xj(:, j) = Y; %Replace the j-th column of X with the constants vector Y
        x_cramer(j) = det(Xj) / det(X); %Applying Cramer's Rule using determinants
    end

    %Displays the Cramer's Rule of X
    disp('Cramer''s Rule:') 
    disp(x_cramer)

    
    A =

         2     0     1     8     0    -2
         3     4     7     3     7     6
        -6     4    -1     2     5     9


    ans =

         2     3    -6
         0     4     4
         1     7    -1
         8     3     2
         0     7     5
        -2     6     9


    ans =

         2     3    -6
         0     4     4
         1     7    -1
         8     3     2
         0     7     5
        -2     6     9


    B =

       3.0000 + 2.0000i  -6.0000 - 7.0000i   1.0000 - 1.0000i
      -5.0000 + 2.0000i   3.0000 + 1.0000i   1.0000 + 7.0000i
       4.0000 - 3.0000i   7.0000 + 8.0000i   0.0000 + 3.0000i


    ans =

       3.0000 - 2.0000i  -5.0000 - 2.0000i   4.0000 + 3.0000i
      -6.0000 + 7.0000i   3.0000 - 1.0000i   7.0000 - 8.0000i
       1.0000 + 1.0000i   1.0000 - 7.0000i   0.0000 - 3.0000i


    ans =

       3.0000 + 2.0000i  -5.0000 + 2.0000i   4.0000 - 3.0000i
      -6.0000 - 7.0000i   3.0000 + 1.0000i   7.0000 + 8.0000i
       1.0000 - 1.0000i   1.0000 + 7.0000i   0.0000 + 3.0000i


    X =

        3.0000    4.0000   -3.0000    3.1416    1.0000
        1.0000   -1.0000    5.0000   -4.0000    6.0000
        3.0000   -2.2361   -1.0000    7.0000   -9.0000
        7.0000    4.0000   -7.0000    8.0000    2.0000
        9.0000    7.0862  -11.0000   -1.2000    2.0000


    Y =

         1
        12
        -7
         2
         0

    Inverse method:
        1.0000
        0.0000
        1.0000
       -0.0000
        1.0000

    Cramer's Rule:
        1.0000
        0.0000
        1.0000
             0
        1.0000

>> 


