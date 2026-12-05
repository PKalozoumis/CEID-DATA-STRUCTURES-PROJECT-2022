# 🌐 CEID-DATA-STRUCTURES-PROJECT-2022

This project was made for the **4th semester** undergraduate course **"Data Structures"** of the **Computer Engineering & Informatics Department (CEID), University of Patras**.

The goal of this project is to implement basic sorting algorithms and data structures with the purpose of understanding and indexing a CSV file containing information about water samples collected between 2000 and 2019 by [California Cooperative Oceanic Fisheries Investigations](https://calcofi.org/).


# Features

- 📈 Basic **sorting algorithms** have been implemented, and can be used to sort the dataset by various fields:

  - Insertion Sort
  - Quick Sort
  - Heap Sort
  - Counting Sort

- 🔎 **Search algorithms** are used to search temperature and phosphate values for a user-defined date:

  - Binary Search
  - Interpolation Search
  - Binary Interpolation Search

- 🌴 An **AVL tree** implementation for performing efficient queries on the dataset

  - The tree can be built on either dates or temperatures, depending on how we want to index our data. The non-indexing field becomes data

  - Because our tree is leaf-oriented, all data is stored on the leaf nodes, and the internal nodes exist purely for routing

  - On date-indexed trees, we can search for, delete or modify any data node. The AVL tree automatically rebalances itself when needed, ensuring that its height remains bounded

  - On temperature-indexed trees, we can query for the dates with the lowest and highest temperatures

  - A node may host more than one data points (e.g. multiple temperatures for the same day), and this is reflected both in the searches and modifications

  - We can also print the entire tree in-order


- 📑 A date-based **hash table with chains** can also be used to efficiently search for data in a similar way to the AVL tree.

  - We can search, modify and delete data in any position


# Sceeenshots

<b>Comparing search algorithms</b> – <i>For roughly uniform sections of the data, interpolation search can be more effective</i><br>
<p align="center">
  <img src="README_ASSETS/search.png" width="90%" />
</p>

<b>AVL creation</b> – <i>Choose between date or temperature index</i><br>
<p align="center">
  <img src="README_ASSETS/avl-create.png" width="50%" />
</p>

<b>Temperature-based AVL</b> – <i>Find minimum and maximum temperatures</i><br>
<p align="center">
  <img src="README_ASSETS/avl-minmax.png" width="50%" />
</p>

<b>Date-based AVL</b> – <i>Search temperatures for a specific date</i><br>
<p align="center">
  <img src="README_ASSETS/avl-search.png" width="50%" />
</p>

<b>Date-based AVL</b> – <i>Insert or update any data point</i><br>
<p align="center">
  <img src="README_ASSETS/avl-modify.png" width="60%" />
</p>

<b>Hashing</b> – <i>Efficient search of any point</i><br>
<p align="center">
  <img src="README_ASSETS/hash.png" width="40%" />
</p>

## Repository Structure

* **sorting**: Sorting algorithms
    * **insertion-quick**: Sorting data by temperature using Insertion Sort and Quicksort and comparing times. Results are stored in CSV files

    * **heap-counting**: Sorting data by phosphate values using Heap Sort and Counting Sort and comparing times. Results are stored in CSV files

* **search**: Search algorithms

    * **binary-search**: Assuming data is sorted by date, use Binary Search and Interpolation Search to find temperature and phosphate values on a user-inputted date

    * **bis**: Same as above, but with Binary Interpolation Search, a variant of the base Interpolation Search.

* **avl-hashing**: AVL Trees (on date or temperature) and Hashing (on date)

# Compilation
First, clone this repository and enter the directory:
```bash
git clone git@github.com:PKalozoumis/CEID-DATA-STRUCTURES-PROJECT-2022.git

cd CEID-DATA-STRUCTURES-PROJECT-2022
```

Install `build-essential`, as it includes GCC and Make which we need to compile C code:
```shell
sudo apt update
sudo apt install build-essential
```

Verify your installation like so:
```shell
gcc --version
make --version
```

To compile, simply go into any of the subdirectories and run the make command:

```shell
make
```

Then, run the executable like so:

```shell
./out
```

# Team Members

This was a team project, and I'm grateful for our great collaboration:


<table align="center">
  <tr>
    <td align="center">
      <a href="https://github.com/PKalozoumis">
        <img src="https://github.com/PKalozoumis.png" width="80" alt="PKalozoumis"/>
        <br/>
        <b>PKalozoumis</b>
      </a>
    </td>
    <td align="center">
      <a href="https://github.com/Nikolis2002">
        <img src="https://github.com/Nikolis2002.png" width="80" alt="Nikolis2002"/>
        <br/>
        <b>Nikolis2002</b>
      </a>
    </td>
    <td align="center">
      <a href="https://github.com/BionicReaper">
        <img src="https://github.com/BionicReaper.png" width="80" alt="BionicReaper"/>
        <br/>
        <b>BionicReaper</b>
      </a>
    </td>
  </tr>
</table>