* duplicated : 중복되는 row 확인

> <http://pandas.pydata.org/pandas-docs/stable/generated/pandas.DataFrame.duplicated.html>

* drop_duplicates : 중복되는 row 제거

> <http://pandas.pydata.org/pandas-docs/stable/generated/pandas.DataFrame.drop_duplicates.html>

* drop : 컬럼 또는 행 삭제
  * axis = 1 이면 컬럼 삭제, 0이면 row 삭제(디폴트)
  * inplace = True면 본래 dataframe에서 제거, False면 제거된 dataframe 리턴(디폴트)
  * 특정 값을 포함한 row 삭제 시, df = df[df.name != 'Kim']

> <http://pandas.pydata.org/pandas-docs/stable/generated/pandas.Series.drop.html#pandas.Series.drop>
> <http://chrisalbon.com/python/pandas_dropping_column_and_rows.html>

* 선택 컬럼 마지막으로 이동, 선택 컬럼을 Y 데이터 프레임으로 분리

```python
cols = data.columns.tolist()
# if you want to move that to the end for Nth col (N start at 0)
cols = cols[:n] + cols[n+1:] + cols[n:n+1]
reorder_column_data = data[cols]
```

```python
cols = data.columns.tolist()
# if you select Nth col for seperate to Y dataframe
Xdata = data[cols[:N] + cols[N+1:]]
Ydata = data[cols[N:N+1]]
```

> <http://stackoverflow.com/questions/13148429/how-to-change-the-order-of-dataframe-columns>


* transpose : 전치

> <http://pandas.pydata.org/pandas-docs/stable/generated/pandas.DataFrame.transpose.html>
