# Write your code here
import sys  # first, we import the module
import random
import time
import json
import os


class DuskersGameSession:

    session_score_table = {}

    rob_in_list = ['░░░░░██████░█████░░░',
                   '░░████░░░░░██░░░███░',
                   '░██░░░░██░░░░░░░░░██',
                   '██░░░░░███░░░░████░█',
                   '█░░░░░░░░░███░░██░░█',
                   '██░░░░░███████░░░░░█',
                   '░███░░░░░░░░░██░░░░█',
                   '░░░████████░░░░░░███',
                   '░░░░░░░░░░████████░░']

    rob_image_string = '''░░░░░██████░█████░░░
░░████░░░░░██░░░███░
░██░░░░██░░░░░░░░░██
██░░░░░███░░░░████░█
█░░░░░░░░░███░░██░░█
██░░░░░███████░░░░░█
░███░░░░░░░░░██░░░░█
░░░████████░░░░░░███
░░░░░░░░░░████████░░'''

    def __init__(self):

        self.game_status = 'main_menu'
        self.main_menu_list = ('[New]  Game', '[Load] Game', '[High] Scores', '[Help]', '[Exit]')

    # printing menu according to the status
    def print_menu(self):
        if self.game_status == 'main_menu':
            print('')
            print(

                '''+=============================================================================+
     ######*   ##*   ##*  #######*  ##*  ##*  #######*  ######*   #######*
     ##*  ##*  ##*   ##*  ##*       ##* ##*   ##*       ##*  ##*  ##*
     ##*  ##*  ##*   ##*  #######*  #####*    #####*    ######*   #######*
     ##*  ##*  ##*   ##*       ##*  ##* ##*   ##*       ##*  ##*       ##*
     ######*    ######*   #######*  ##*  ##*  #######*  ##*  ##*  #######*
                         (Survival ASCII Strategy Game)
+=============================================================================+''')
            print('')
            for item in self.main_menu_list:
                print(item)
            print('\nYour command:')
            return
        if self.game_status == 'creating_hero':
            print('Enter your name:')
            return
        if self.game_status == 'hero_readyness_checking':
            print('Are you ready to begin?')
            print('    [Yes] [No] Return to Main [Menu]')
            print('\nYour command:')
            return
        if self.game_status == 'high_scores':
            high_score_table.print_high_scores()
            print('\n   [Back]\n')
            return
        if self.game_status == 'hub':
            game_session.print_hub_with_ghosts(hero.robot_count)
            return
        if self.game_status == 'game_menu':
            print('''                          |==========================|
           |            MENU          |
           |                          |
           | [Back] to game           |
           | Return to [Main] Menu    |
           | [Save] and exit          |
           | [Exit] game              |
           |==========================|''')
            print('\nYour command:')
            return
        if self.game_status == 'exploration':
            anime.dots_animation('Searching')
            world.print_list_of_visible_locations()
            print('\n[S] to continue searching')
            print('\nYour command:', end='')
            return
        if self.game_status == 'nothing_found':
            print('Nothing more in sight.\n      [Back]')
            print('\nYour command:', end='')
            return
        if self.game_status == 'load_game' or self.game_status == 'save_game':
            print('Select save slot:')
            load_save_module.print_slot_list()
            print('\nYour command:', end='')
            return
        if self.game_status == 'store':
            store_module.print_list_of_products()
            print('\nYour command:', end='')
            return
        if self.game_status == 'no_money':
            print('Not enough titanium!')
            print('\nYour command:', end='')
            return





    # changing status
    def change_game_status(self, game_status):
        self.game_status = game_status

    # printing high score
    def print_high_scores(self):
        if DuskersGameSession.session_score_table:
            for score in DuskersGameSession.session_score_table:
                print(score)
        else:
            print('No scores to display.')

    # printing the HUB
    def print_hub_with_ghosts(self, number_of_robots):

        print('+==============================================================================+')
        rob_list_split = DuskersGameSession.rob_image_string.split('\n')

        for line in rob_list_split:
            end_string = ' | '
            for i in range(number_of_robots):
                if i == number_of_robots - 1:
                    end_string = '\n'
                print(line, end=end_string)
        spaces = (66 - len(str(hero.titanium_amount))) * ' '
        print('+==============================================================================+')
        print('| Titanium:',str(hero.titanium_amount) + spaces,'|')
        print('''+==============================================================================+
|                  [Ex]plore                          [Up]grade                |
|                  [Save]                             [M]enu                   |
+==============================================================================+''')

    def print_ghost(self):
        print('''░░░░░██████░█████░░░
░░████░░░░░██░░░███░
░██░░░░██░░░░░░░░░██
██░░░░░███░░░░████░█
█░░░░░░░░░███░░██░░█
██░░░░░███████░░░░░█
░███░░░░░░░░░██░░░░█
░░░████████░░░░░░███
░░░░░░░░░░████████░░
''')



class DuskersPlayer:
    def __init__(self, name):
        self.name = name
        self.if_ready = False
        self.titanium_amount = 0
        self.robot_count = 3
        self.encounter_rate_visibility = False
        self.titanium_visibility = False


    def change_if_ready(self, if_ready):
        self.if_ready = if_ready

class LoadSaveGame:
    def __init__(self):
        self.all_slots_dict = {'slot1':{}, 'slot2':{}, 'slot3':{}}
        if not os.path.isfile("save_file.json"):
            save_file = open('save_file.json', 'x')
            json.dump(self.all_slots_dict, save_file)
            save_file.close()
        else:
            save_file = open('save_file.json', 'r')
            self.all_slots_dict = json.load(save_file)
            save_file.close()

    def save_game_in_slot_no(self, slot_no):

        slot_key = 'slot' + str(slot_no)
        current_time = time.strftime("%Y-%m-%d %H:%M", time.localtime())
        slot_dict = {'player-name': hero.name,
                     'Titanium': hero.titanium_amount,
                     'Robots': hero.robot_count,
                     'last save': current_time,
                     'encounter_rate': hero.encounter_rate_visibility,
                     'titanium_visibility': hero.titanium_visibility}
        save_file = open('save_file.json', 'w')
        self.all_slots_dict[slot_key] = slot_dict
        json.dump(self.all_slots_dict, save_file)
        save_file.close()
        print(
            '          |==============================|\n          |    GAME SAVED SUCCESSFULLY  |\n          |==============================|')

    def load_game_in_slot_no(self, slot_no):
        save_file = open('save_file.json', 'r')
        self.all_slots_dict = json.load(save_file)
        slot_key = 'slot' + str(slot_no)
        if self.all_slots_dict[slot_key] == {}:
            print('Empty slot!')
            save_file.close()
            return False
        else:
            slot_dict = self.all_slots_dict[slot_key]
            hero.name = slot_dict['player-name']
            hero.titanium_amount = slot_dict['Titanium']
            hero.encounter_rate_visibility = slot_dict['encounter_rate']
            hero.titanium_visibility = slot_dict['titanium_visibility']
            hero.robot_count = slot_dict['Robots']
            print('          |==============================|\n          |    GAME LOADED SUCCESSFULLY  |\n          |==============================|')
            print(f'Welcome back, commander {hero.name}!')
            save_file.close()
            return True


    def print_slot_list(self):
        save_file = open('save_file.json', 'r')
        self.all_slots_dict = json.load(save_file)
        for i in range(3):
            print(f'[{str(i + 1)}] ',end = '')
            slot_key = 'slot' + str(i + 1)
            if self.all_slots_dict[slot_key] == {}:
                print('empty')
            else:
                slot_dict = self.all_slots_dict[slot_key]
                upgrades_string = ''
                if slot_dict['titanium_visibility']:
                    upgrades_string += 'titanium_scan'
                if slot_dict['encounter_rate']:
                    upgrades_string += 'enemy_info'
                print(f'{slot_dict['player-name']} Titanium: {slot_dict['Titanium']} Robots: {slot_dict['Robots']} Last save: {slot_dict['last save']} Upgrades: {upgrades_string}')
        save_file.close()



class DuskersWorld:
    def __init__(self, available_locations):
        self.available_locations = available_locations
        self.dict_of_locations_to_explore = {}
        self.visible_locations = 1
        self.number_of_locations_to_explore = 0


    def generate_explorable_locations(self):
        self.number_of_locations_to_explore = random.randint(1, 9)
        self.dict_of_locations_to_explore = {}
        self.visible_locations = 0


        # for i in range(self.number_of_locations_to_explore):
        #     i_string = str(i + 1)
        #     self.dict_of_locations_to_explore[i_string] = random.choice(self.available_locations)

    def find_one_more_location(self):
        if self.visible_locations == self.number_of_locations_to_explore:
            return False
        else:
            self.visible_locations += 1
            new_location = random.choice(self.available_locations)
            titanium = random.randint(10,100)
            enc_rate = random.random()
            self.dict_of_locations_to_explore[str(self.visible_locations)] = [new_location, titanium, enc_rate]

            return True

    def print_list_of_visible_locations(self):
        # print(self.dict_of_locations_to_explore)
        for i in range(self.visible_locations):
            if hero.titanium_visibility:
                titanium_amount = ' Titanium: ' + str(self.dict_of_locations_to_explore[str(i + 1)][1])
            else:
                titanium_amount = ''
            if hero.encounter_rate_visibility:
                encounter_rate = 'Encounter Rate: ' + str(round(100 * self.dict_of_locations_to_explore[str(i + 1)][2])) + '%'
            else:
                encounter_rate = ''
            print(f'[{i + 1}] {self.dict_of_locations_to_explore[str(i + 1)][0]}{titanium_amount} {encounter_rate}')

    def deploying_robot(self, location_no):
        anime.dots_animation('Deploying robots')
        second_number = random.random()
        if self.dict_of_locations_to_explore[location_no][2] > second_number:
            # encounter happens, robot is lost
            print('Enemy encounter!!!')
            hero.robot_count -= 1
            if hero.robot_count:
                print(f'{self.dict_of_locations_to_explore[location_no][0]} explored successfully, 1 robot lost..')
                lumps_acquired = self.dict_of_locations_to_explore[location_no][1]
                hero.titanium_amount += lumps_acquired
                print(f'Acquired {lumps_acquired} lumps of titanium')

        else:
            print(f'{self.dict_of_locations_to_explore[location_no][0]} explored successfully, with no damage taken.')
            lumps_acquired = self.dict_of_locations_to_explore[location_no][1]
            hero.titanium_amount += lumps_acquired
            print(f'Acquired {lumps_acquired} lumps of titanium')




class AnimationMaker:

    def __init__(self, min_dur_of_ani, max_dur_of_ani):
        self.min_dur = min_dur_of_ani
        self.max_dur = max_dur_of_ani

    def dots_animation(self, text):
        print(text, end='')
        for i in range(5):
            # time.sleep(self.max_dur)
            print('.', end='')
        print('\n')

class Store:

    def __init__(self):

        self.products = {'1': {'product_name': 'Titanium Scan', 'price': 250},
                         '2': {'product_name': 'Enemy Encounter Scan', 'price': 500},
                         '3': {'product_name': 'New Robot', 'price': 1000}}

    def affordable(self, product_number):
        return self.products[product_number]['price'] <= hero.titanium_amount

    def buy_product(self, product_number):
        hero.titanium_amount -= self.products[product_number]['price']
        if product_number == '1':
            hero.titanium_visibility = True
            print('Purchase successful. You can now see how much titanium you can get from each found location.')
            return
        if product_number == '2':
            hero.encounter_rate_visibility = True
            print('Purchase successful. You will now see how likely you will encounter an enemy at each found location.')
            return
        if product_number == '3':
            hero.robot_count += 1
            print('Purchase successful. You now have an additional robot')
            return



    def print_list_of_products(self):
        print('''                       |================================|
                       |          UPGRADE STORE         |
                       |                         Price  |''')
        for product_key in self.products.keys():
            whitespaces = ' ' * (25 - len(str(self.products[product_key]['product_name'])) - len(str(self.products[product_key]['price'])))
            print('                       | [' + product_key + '] ' + str(self.products[product_key]['product_name']) + whitespaces + str(self.products[product_key]['price']) + '  |')
        print('''                       |                                |
                       | [Back]                         |
                       |================================|''')


class HighScore:
    def __init__(self):
        self.all_high_score_dict = {}
        if not os.path.isfile("high_score.json"):
            hs_save_file = open('high_score.json', 'x')
            json.dump(self.all_high_score_dict, hs_save_file)
            hs_save_file.close()
        else:
            hs_save_file = open('high_score.json', 'r')
            self.all_high_score_dict = json.load(hs_save_file)
            hs_save_file.close()

    def save_high_score(self, name, score):

        new_high_score_dict = {}
        if self.all_high_score_dict:
            counter = 1
            score_added = False
            for score_value in self.all_high_score_dict.values():
                if score > score_value[1] and not score_added:
                    new_high_score_dict[str(counter)] = [name, score]
                    counter += 1
                    score_added = True
                    if counter == 11:
                        break
                new_high_score_dict[str(counter)] = score_value
                counter += 1
                if counter == 11:
                    break

            if not score_added:
                new_high_score_dict[str(counter)] = [name, score]

            self.all_high_score_dict = new_high_score_dict

        else:
            self.all_high_score_dict[1] = [name, score]

        hs_save_file = open('high_score.json', 'w')
        json.dump(self.all_high_score_dict, hs_save_file)
        hs_save_file.close()


    def print_high_scores(self):
        hs_save_file = open('high_score.json', 'r')
        self.all_high_score_dict = json.load(hs_save_file)
        hs_save_file.close()
        i = 0
        print('\n  High Score:\n')
        for score in self.all_high_score_dict.values():
            i = i + 1
            print(f'({i}) {score[0]} {score[1]}')


if __name__ == '__main__':


    args = sys.argv   # we get the list of arguments from command line
    # print(args)
    if args:  # we really have got the argument
        random.seed(args[1])  # the seed being the first
        min_dur_of_ani = int(args[2])  # the minimum duration of animations "0" means disabled
        max_dur_of_ani = int(args[3])  # the maximum duration of animations; "0" means disabled
        names_of_locations_split = args[4].split(',')  #names of possible locations separated by a comma
        # print('hello')
    # that each word in a location should be separated by an underscore character _.
    # If there are no arguments, the seed should be default, as well as the animation duration and location names (ones that you hardcoded).


    else: # default
        random.seed(100)
        min_dur_of_ani = 0
        max_dur_of_ani = 0
        names_of_locations_split = 'High_street,Green_park,Destroyed_Arch'.split(',')

    anime = AnimationMaker(min_dur_of_ani, max_dur_of_ani)


    game_session = DuskersGameSession()
    load_save_module = LoadSaveGame()
    world = DuskersWorld(names_of_locations_split)
    hero = DuskersPlayer('')
    store_module = Store()
    high_score_table = HighScore()


    while game_session.game_status != 'begin_game':

        # print actual menu(according to the status), take input command
        game_session.print_menu()
        command_raw = input()
        command = command_raw.lower()


        # checking the command in main menu
        if game_session.game_status == 'main_menu':
            if command == 'exit':
                print('Thanks for playing, bye!')
                break
            if command == 'new':
                game_session.change_game_status('creating_hero')
                continue
            if command == 'load':
                game_session.change_game_status('load_game')
                continue
            if command == 'high':
                game_session.change_game_status('high_scores')

                continue
            if  command == 'help':
                game_session.change_game_status('help')
                print('Coming SOON! Thanks for playing!')
                break
            print('Invalid input')
            continue

        # creating hero and change status to readiness check
        if game_session.game_status == 'creating_hero':
            hero = DuskersPlayer(command_raw)
            print('Greetings, commander ', hero.name)
            game_session.change_game_status('hero_readyness_checking')
            continue

        # readiness check menu
        if game_session.game_status == 'hero_readyness_checking':
            if command == 'yes':
                hero.change_if_ready(True)
                game_session.change_game_status('hub')

                # print("Great, now let's go code some more ;)")
                continue
            if command == 'no':
                hero.change_if_ready(False)
                print('How about now.')
                continue
            if command == 'menu':
                game_session.change_game_status('main_menu')
                continue
            print('Invalid input')
            continue

        # highscore menu
        if game_session.game_status == 'high_scores':
            if command == 'back':
                game_session.change_game_status('main_menu')
                continue

        # hub menu
        if game_session.game_status == 'hub':
            if command == 'm':
                game_session.change_game_status('game_menu')
                continue
            if command == 'save':
                game_session.change_game_status('save_game')
                continue
            if command == 'ex':
                game_session.change_game_status('exploration')
                world.generate_explorable_locations()
                world.find_one_more_location()
                continue
            if command == 'up':
                game_session.change_game_status('store')
                continue

        # game_menu
        if game_session.game_status == 'game_menu':
            if command == 'main':
                game_session.change_game_status('main_menu')
                continue
            if command == 'back':
                game_session.change_game_status('hub')
                continue
            if command == 'save':
                game_session.change_game_status('save_game')
                continue
            if command == 'exit':
                print('Coming SOON! Thanks for playing!')
                break

        # exploration menu (searching)
        if game_session.game_status == 'exploration' or game_session.game_status == 'nothing_found':
            if command == 's':
                if world.find_one_more_location():
                    game_session.change_game_status('exploration')
                    continue
                else:
                    game_session.change_game_status('nothing_found')
                    continue
            if command == 'back':
                game_session.change_game_status('hub')
                continue
            if command in world.dict_of_locations_to_explore.keys():
                world.deploying_robot(command)

                if hero.robot_count == 0:  # the end of robots
                    print('''Mission aborted, the last robot lost...
                        |==============================|
                        |          GAME OVER!          |
                        |==============================|''')
                    high_score_table.save_high_score(hero.name, hero.titanium_amount)
                    game_session.change_game_status('main_menu')
                    continue
                else:
                    game_session.change_game_status('hub')
                    continue

        # load menu
        if game_session.game_status == 'load_game':
            if command in ['1','2','3']:
                if load_save_module.load_game_in_slot_no(command):
                    game_session.change_game_status('hub')
                continue
            if command == 'back':
                game_session.change_game_status('main_menu')
                continue

        # save menu
        if game_session.game_status == 'save_game':
            if command in ['1','2','3']:
                load_save_module.save_game_in_slot_no(command)
                game_session.change_game_status('hub')
                continue

            if command == 'back':
                game_session.change_game_status('main_menu')
                continue

        # Store menu
        if game_session.game_status == 'store' or game_session.game_status == 'no_money':
            if command in ['1', '2', '3']:
                if store_module.affordable(command):
                    store_module.buy_product(command)
                    game_session.change_game_status('hub')
                    continue
                else:
                    print('Not enough titanium!')
                    game_session.change_game_status('no_money')
                    continue
            if command == 'back':
                game_session.change_game_status('hub')
                continue



        print('Invalid input')
        continue

