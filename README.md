import time

# ---------- MERGE SORT ----------
def merge_sort(arr):
    if len(arr) <= 1:
        return arr
    mid = len(arr) // 2
    left = merge_sort(arr[:mid])
    right = merge_sort(arr[mid:])
    return merge(left, right)

def merge(left, right):
    result = []
    i = j = 0
    while i < len(left) and j < len(right):
        if left[i] <= right[j]:
            result.append(left[i])
            i += 1
        else:
            result.append(right[j])
            j += 1
    result.extend(left[i:])
    result.extend(right[j:])
    return result

# ---------- BINARY SEARCH ----------
def binary_search(arr, target):
    low = 0
    high = len(arr) - 1
    while low <= high:
        mid = (low + high) // 2
        if arr[mid] == target:
            return mid
        elif target < arr[mid]:
            high = mid - 1
        else:
            low = mid + 1
    return -1

# ---------- EXAMPLE EXECUTION ----------
delivery_points = [45, 12, 78, 23, 56, 89, 7, 34, 18, 67]

print("Original Delivery Points:", delivery_points)

sorted_points = merge_sort(delivery_points)
print("Sorted Delivery Points:", sorted_points)

target = 56
index = binary_search(sorted_points, target)
print("Search Result:", index)
