Welcome to the C_MPI_Ghost_Matrix wiki!

# Introduction

This library was designed primarily to make using MPI commands easier when dealing with a simple 2d grid. Take for instance a square grid. If we have 9 processors we will want to split the grid up into 9 sub-squares. Each of these sub-squares will handle part of the work. However, we will assume that to run any calculation on the sub-squares we also have to know some information about some of the points in the neighboring sub-squares. This is why we introduce ghost rows and ghost columns. The core matrix is composed of the elements each processor must calculate the ghost-rows and ghost-cols are used to provide supporting information about the neighboring sub-squares. 