
(一)解决RecyclerView刷新数据的时候，焦点错乱问题
（1） 允许adapter设置item id;
     setHasStableIds(true)
（2）adapter中复写getItemId方法
      @Override
    public long getItemId(int position) {
        return position;
    }
（3）RecyclerView不允许item使用动画
   setItemAnimator(null);