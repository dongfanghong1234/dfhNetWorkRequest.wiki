 PostHttpRequestBuilder postHttpRequestBuilder = new PostHttpRequestBuilder();
        postHttpRequestBuilder.postUrl("http://v5.pc.duomi.com/search-ajaxsearch-searchal")
                .params("kw", "ss")
                .params("pi", "1")
                .params("pz", "1")
                .retryCount(2)
                .execute(new BaseCallBack() {
                    @Override
                    public void onSuccess(String data) {
//                        Log.i("TAG",data);
                        textView.setText(data);
                    }

                    @Override
                    public void onFail(String error) {
                        textView.setText(error);
                    }
                });