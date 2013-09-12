<form class="form-horizontal" role="form">
	<div class="col-lg-12">
		<div class="list-group">
			<span class="label label-success">Asterisk</span>
		</div>
		<div class="form-group">
			<label for="inputEmail1" class="col-lg-4">Главный контекст</label>
			<div class="col-lg-7">
			  <input type="1111111111" class="form-control" id="input1" placeholder="from-sip">
			</div>
		</div>
		<div class="form-group">
			<label for="inputPassword1" class="col-lg-4">Контекст для перезвона</label>
			<div class="col-lg-7">
			  <input type="" class="form-control" id="input2" placeholder="out">
			</div>
		</div>  
		<div class="form-group">
			<label for="inputPassword1" class="col-lg-4">ROBO контекст</label>
			<div class="col-lg-7">
			  <input type="robo" class="form-control" id="input2" placeholder="robo">
			</div>
		</div>	
		<div class="form-group">
			<label for="inputPassword1" class="col-lg-4">Ограничение времени разговора с водителем</label>
			<div class="col-lg-7">
			  <input type="" class="form-control" id="input2" placeholder="Время указывается в секундах">
			</div>
		</div>	
		<div class="form-group">
			<label for="inputPassword1" class="col-lg-4">ROBO: Сколько раз пробовать дозвониться клиенту</label>
			<div class="col-lg-7">
			  <input type="" class="form-control" id="input2" placeholder="5">
			</div>
		</div>
		<div class="form-group">
			<label for="inputPassword1" class="col-lg-4">ROBO: Приглашение клиента с диспетчерской (ROBO)</label>
			<div class="col-lg-4">
				<label class="checkbox-inline">
				  <input type="checkbox" id="inlineCheckbox1" value="option1"> ВКЛ.
				</label>
				<label class="checkbox-inline">
				  <input type="checkbox" id="inlineCheckbox2" value="option2"> ВЫКЛ.
				</label>
			</div>	
		</div>
		<div class="form-group">
			<label for="inputPassword1" class="col-lg-4">Максимальный период перезвона в сек.</label>
			<div class="col-lg-7">
			  <input type="password" class="form-control" id="input2" placeholder="1800">
			</div>
		</div>	
		<div class="form-group">
			<label for="inputPassword1" class="col-lg-4">Префикс при перезвоне водителю.</label>
			<div class="col-lg-7">
			  <input type="password" class="form-control" id="input2" placeholder="">
			</div>
		</div>		
		<div class="form-group">
			<label class="col-lg-4">Аварийная перезагрузка Asterisk</label>
			<div class="col-lg-7">
			  <button type="submit" class="btn btn-danger">Перезапуск</button>
			</div>
		</div>	
		<div class="form-group">
			<label class="col-lg-4">Аварийная перезагрузка USB SMS</label>
			<div class="col-lg-7">
			  <button type="submit" class="btn btn-danger">Перезапуск</button>
			</div>
		</div>	
		
		<div class="list-group">
			<label for="Asterisk" class="label label-success">Система</label>
		</div>	
		<div class="form-group">
			<label for="inputPassword1" class="col-lg-4">Страна</label>
			<div class="col-lg-7">
			  <label for="inputPassword1" class="col-lg-4 label label-info"><h5>Украина</h5></label>
			</div>
		</div> 	
		<div class="form-group">
			<label for="inputPassword1" class="col-lg-4">Город</label>
			<div class="col-lg-7">
			  <label for="inputPassword1" class="col-lg-4 label label-info"><h5>Горловка</h5></label>
			</div>
		</div> 
		<div class="form-group">
			<label for="inputPassword1" class="col-lg-4">Организация</label>
			<div class="col-lg-7">
			  <input type="taxi_name" class="form-control" id="input2" placeholder="Taxi" value="{{Config::get('doncode.taxi_name')}}">
			</div>
		</div>			
		<div class="form-group">
			<label for="inputPassword1" class="col-lg-4">Директор</label>
			<div class="col-lg-7">
			  <input type="director" class="form-control" id="input2" placeholder="Сергей Олегович" value="{{Config::get('doncode.director')}}" >
			</div>
		</div>			
		<div class="form-group">
			<label for="inputPassword1" class="col-lg-4">Телефон директора</label>
			<div class="col-lg-7">
			  <input type="director_phone" class="form-control" id="input2" placeholder="+380953333331" value="{{Config::get('doncode.director_phone')}}">
			</div>
		</div>			
		<div class="form-group">
			<label for="inputPassword1" class="col-lg-4">Валюта</label>
			<div class="col-lg-7">
			  <input type="password" class="form-control" id="input2" placeholder="$">
			</div>
		</div>			
		<div class="form-group">
			<label for="inputPassword1" class="col-lg-4">Префикс</label>
			<div class="col-lg-7">
			  <input type="password" class="form-control" id="input2" placeholder="+380">
			</div>
		</div>			
		<div class="form-group">
			<label for="inputPassword1" class="col-lg-4">Время начала работы 1-й смены</label>
			<div class="col-lg-7">
			  <input type="password" class="form-control" id="input2" placeholder="07:00" value="{{Config::get('doncode.taxi_smena1')}}">
			</div>
		</div>			
		<div class="form-group">
			<label for="inputPassword1" class="col-lg-4">Время начала работы 2-й смены</label>
			<div class="col-lg-7">
			  <input type="password" class="form-control" id="input2" placeholder="19:00" value="{{Config::get('doncode.taxi_smena2')}}">
			</div>
		</div>		
		<div class="form-group">
			<label for="inputPassword1" class="col-lg-4">Оплачивать диспетчерам только выполненые заказы</label>
			<div class="col-lg-4">
				<label class="checkbox-inline">
				  <input type="checkbox" id="inlineCheckbox1" value="option1"> ВКЛ.
				</label>
				<label class="checkbox-inline">
				  <input type="checkbox" id="inlineCheckbox2" value="option2"> ВЫКЛ.
				</label>
			</div>
		</div>
		<div class="form-group">
			<label for="inputPassword1" class="col-lg-4">Отображать подсказки</label>
			<div class="col-lg-4">
				<label class="checkbox-inline">
				  <input type="checkbox" id="inlineCheckbox1" value="option1"> ВКЛ.
				</label>
				<label class="checkbox-inline">
				  <input type="checkbox" id="inlineCheckbox2" value="option2"> ВЫКЛ.
				</label>
			</div>
		</div>	
		<div class="list-group">
			<label for="1" class="label label-success">Обмен заказами:</label> <label for="1" class="label label-success">Включен</label>
		</div>
		<div class="form-group">
			<label for="inputPassword1" class="col-lg-4">Хост обмена</label>
			<div class="col-lg-7">
			  <input type="password" class="form-control" id="input2" placeholder="">
			</div>
		</div>			
		<div class="form-group">
			<label for="inputPassword1" class="col-lg-4">Логин на сайте</label>
			<div class="col-lg-7">
			  <input type="password" class="form-control" id="input2" placeholder="">
			</div>
		</div>		
		<div class="form-group">
			<label for="inputPassword1" class="col-lg-4">Пароль</label>
			<div class="col-lg-7">
			  <input type="password" class="form-control" id="input2" placeholder="">
			</div>
		</div>		
		<div class="form-group">
			<label for="inputPassword1" class="col-lg-4">Ключ к обмену</label>
			<div class="col-lg-7">
			  <input type="password" class="form-control" id="input2" placeholder="">
			</div>
		</div>	
		<div class="form-group">
			<div class="col-lg-1">
			  <button type="submit" class="btn btn-primary">Сохранить</button>
			</div>
		</div>
	</div>	
</form>